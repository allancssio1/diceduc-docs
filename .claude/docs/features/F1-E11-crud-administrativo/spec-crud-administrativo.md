# F1-E11 — CRUD administrativo

## Cabeçalho

| Campo | Valor |
| --- | --- |
| Épico | F1-E11 — CRUD administrativo |
| Fase | F1 (MVP) |
| Prioridade | Must |
| Estimativa | GG (cresceu: documentos CPF/CNPJ e telas por permissão entraram como retrofit) |
| Bounded context(s) | `tenancy`, `people`, `iam`, `academic` (validação de horário) + `core/documents` (novo) |
| Depende de | F1-E0A, F1-E01, F1-E05 (`ScheduleSlot`), F1-E08 (áreas do web), F1-E09 (`UserRole.schoolId`, `AuditLogger`, `PermissionsGuard`), F1-E10 (`User.person`) — todos 🟢 |
| Rastreabilidade | [`BACKLOG.md`](../../../BACKLOG.md) — buscar por `### F1-E11` para histórias/critérios completos (referência, não leitura obrigatória) |

## Objetivo

Dar ao admin do grupo e à secretaria o ciclo completo (listar, buscar, editar, inativar) sobre escolas, alunos, professores e funcionários; permitir que professor/funcionário atue em mais de uma escola do grupo, com transferência e papel por escola; validar CPF/CNPJ (inclusive o CNPJ alfanumérico); e esconder no web tudo que o usuário não tem permissão de usar.

## Histórias cobertas

- `F1-E11-U01` — Admin do grupo edita dados do grupo e das escolas; inativa/reativa escola.
- `F1-E11-U02` — Secretaria lista, busca, edita e inativa alunos.
- `F1-E11-U03` — Secretaria lista, busca, edita e inativa professores (bloqueia se houver aulas atribuídas).
- `F1-E11-U04` — Secretaria lista, busca, edita e inativa funcionários (inativar bloqueia login).
- `F1-E11-U05` — Admin do grupo transfere professor/funcionário entre escolas do grupo.
- `F1-E11-U06` — Atribuir, promover e despromover o papel de uma pessoa em cada escola.

## Decisões resolvidas nesta spec

Fechadas com o usuário em 2026-10-24. Cada uma está detalhada na seção indicada; esta lista é o índice.

| # | Decisão | Onde |
| --- | --- | --- |
| D1 | **Vínculo N:N pessoa↔escola.** `Teacher`/`Staff` passam a ser group-level; a presença numa escola é o model `PersonSchoolLink` (com `status`). | Modelo de domínio, Persistência |
| D2 | **Aulas atribuídas bloqueiam** inativação e transferência de professor até reatribuir (`409` com os horários). | Use cases `people` |
| D3 | **CPF editável com checagem**, só por `PRINCIPAL`, `VICE_PRINCIPAL` (papel novo) ou `ADMIN`. | Use cases `people` |
| D4 | **CPF e CNPJ validados por dígito verificador**, com suporte ao **CNPJ alfanumérico**; função que reconhece o modelo do documento; banco guarda só letras/números, sem máscara. | Documentos (CPF/CNPJ) |
| D5 | **Professor só recebe horário em escola onde tem vínculo ativo** — validado na criação/edição de horário, na tela e auditado na migração. | Horários |
| D6 | **Inativar não remove papel.** Inativar pessoa (ou desativar conta) só muda o status; os papéis atribuídos/promovidos permanecem. Só a U06 (ação explícita) tira papel. | Use cases `people`, `iam` |
| D7 | **Transferência apaga o vínculo de origem** do banco (não fica vínculo "encerrado"). O histórico da movimentação fica na trilha de auditoria. | Transferência |
| D8 | **Admin transfere sem estar logado na escola de origem** (`fromSchoolId` explícito) e enxerga professores/funcionários do grupo todo. | Transferência, HTTP |
| D9 | **Busca com seletor de campo** (`searchBy`: nome, CPF e, em funcionários, função). | Listagens |
| D10 | **Telas, menus, listagens e ações do web limitadas a papéis/permissões**: o que o usuário não pode usar não aparece. `GET /me` passa a devolver papéis e permissões efetivos da sessão. | Frontend — controle de acesso |
| D11 | **Auditoria por escopo**: `ADMIN` vê a trilha do próprio group inteiro (nunca de outro tenant); qualquer outro papel — inclusive `PRINCIPAL` — vê só a trilha da escola da sessão. Ação feita por admin aparece como **"Admin do grupo"** no lugar do usuário. Filtro de módulo vira select com rótulos em português, e a tabela mostra o rótulo. Sem coluna nova de escola. | Auditoria |
| D12 | **Papel em outra escola** (`PUT /users/:userId/schools/:schoolId/roles` e `POST /users/:userId/roles`) fica como está: quem tem `iam` EDIT atribui em qualquer escola do group, respeitando a anti-escalada. Sem restrição extra. | Use cases `iam` |
| D13 | **`GET /students` sem `status` devolve todos os status.** | Listagens |

Consequências derivadas (não precisam de nova decisão):

- **Novo `RoleName` `VICE_PRINCIPAL`** (vice-direção): permissões padrão iguais às de `PRINCIPAL`; privilegiado na anti-escalada (só `ADMIN` atribui/remove).
- **Aluno não muda de modelo.** `Student` continua operacional (`schoolId` próprio); "inativar aluno" já existe (`PATCH /students/:studentId/status`, F1-E01) e é reusado — U02 só acrescenta listagem, busca e edição.
- **Mudança de papel vale imediatamente**: `PermissionsGuard` já lê `UserRole` do banco a cada request (F1-E09) — cumpre com folga "vale no próximo login".


## Multi-tenancy

Mecanismo em [`arquitetura-ignite.md` §11](../../../arquitetura-ignite.md#11-multi-tenancy-fundacional-desde-o-dia-zero). O que muda nesta ficha:

- **`Teacher`/`Staff` ficam sem `schoolId`** → a tenant-scope extension passa a escopá-los só por `groupId` (como `Guardian`). Consequência: `findById` enxerga professor de outra escola do group. **Toda leitura/edição de professor/funcionário no escopo de uma escola checa vínculo na escola da sessão** (`PersonSchoolLinksRepository.findInSession`, escopado automaticamente por ser operacional); sem vínculo → `404`. `GetTeacherScheduleUseCase` (F1-E05) ganha essa mesma checagem. Exceção explícita: as rotas de escopo de grupo do `ADMIN` (D8).
- **`findByCpf` de `Teacher`/`Staff` deixa de precisar de `prisma.raw`** (o escopo por group passa a ser o natural). Remover o `raw` desses dois métodos; `Student.findByCpf` continua com `raw`.
- **`PersonSchoolLink` é operacional** (`groupId` + `schoolId`): listar "professores desta escola" sai de graça do escopo automático.
- **Escrita/leitura em escola diferente da sessão** (transferência com `fromSchoolId`/`toSchoolId`, papel por escola, listagem de grupo do admin, checagem de horários na origem) usa `prisma.raw` com `groupId` de `GroupContext.get()` filtrado à mão — mesma exceção controlada de `PrismaUserRolesRepository`. Toda escola recebida na requisição é **validada antes** (`SchoolsRepository.findById` + `school.groupId === groupId`), nunca aceita só pelo id.
- **`Group`/`School` são root models** (fora da extension): os use cases de edição comparam `groupId` da entidade com o do `GroupContext` à mão (padrão de `AssignRoleToUserUseCase`); outro tenant → `404`.
- Atualizar o comentário de `PrismaService.raw` (`prisma.service.ts`) com a lista nova de usos permitidos: `Student.findByCpf`, `UserRolesRepository`, os métodos cross-school de `PersonSchoolLinksRepository` e `ScheduleSlotsRepository.findActiveByTeacherInSchool`.

### Login de professor/funcionário respeita o vínculo

Hoje `UserRolesRepository.canAccessSchool` deixa um usuário **sem nenhum `UserRole`** logar em qualquer escola (contas anteriores ao F1-E09), e como D6 mantém os papéis de quem é inativado, o vínculo é quem precisa barrar o acesso. Regra nova em `AuthenticateUseCase` e `RefreshSessionUseCase` (F1-E10), avaliada **antes** de `canAccessSchool`, quando `user.person.type` é `TEACHER` ou `STAFF`:

- sem papel group-wide → exige `PersonSchoolLink` **`ACTIVE`** na escola do login;
- com papel group-wide (ex.: mantenedora) → exige ao menos um vínculo `ACTIVE` em qualquer escola do group;
- falhou → `SchoolAccessDeniedError` (já existe; o web já mostra a mensagem).

Demais usuários (sem `person`, `GUARDIAN`, `STUDENT`): regra atual inalterada.

`ListMyAccessibleSchoolsUseCase` (F1-E09, `GET /me/accessible-schools`, usado para trocar de escola) aplica o mesmo filtro: para `TEACHER`/`STAFF` sem papel group-wide, devolve só as escolas com vínculo `ACTIVE` (interseção com as de `UserRole`) — senão listaria escolas onde o login falharia. Como o refresh também checa, uma sessão aberta perde acesso na próxima renovação depois da inativação; as permissões continuam valendo até lá (papéis não mudam — D6). `ponytail:` janela = vida do access token; se precisar de corte imediato, checar o vínculo no `PermissionsGuard`.

## Documentos (CPF/CNPJ) — `diceduc-api/src/core/documents/`

### Formatos (pesquisa, 2026-10)

- **CNPJ alfanumérico** (IN RFB nº 2.229/2024; Nota Técnica COCAD/SUARA/RFB nº 49/2024): emitido desde 31/07/2026, convive com o numérico. 14 posições: as 12 primeiras (raiz + ordem) aceitam `0-9` e `A-Z`; as 2 últimas (DV) são sempre numéricas. DV por módulo 11: valor de cada caractere = código ASCII − 48 (`'0'..'9'` → 0–9, `'A'` → 17 … `'Z'` → 42); pesos do 1º DV `5,4,3,2,9,8,7,6,5,4,3,2`, do 2º DV `6,5,4,3,2,9,8,7,6,5,4,3,2` (sobre os 12 + 1º DV); resto < 2 → `0`, senão `11 − resto`. Para CNPJ só numérico o cálculo é idêntico ao tradicional. Exemplo oficial: `12.ABC.345/01DE-35`. Máscara: `XX.XXX.XXX/XXXX-XX`.
- **CPF continua só numérico.** Não existe CPF alfanumérico oficial (nenhuma norma da Receita até esta data; circulam boatos). 11 dígitos, DV módulo 11 com pesos 10→2 e 11→2, mesma regra de resto. Se a Receita mudar o CPF no futuro, só `cpf.ts` (e o espelho no web) muda.

Já existe `Cnpj` VO correto (com alfanumérico) em `domain/tenancy/enterprise/entities/valueObjects/cnpj.ts` (F1-E0A). Ele é **movido** para `core/documents/` (não duplicado) e `tenancy` passa a importar de lá.

### Arquivos e contratos

| Arquivo | Exporta | Comportamento |
| --- | --- | --- |
| `normalize-document.ts` | `normalizeDocument(raw: string): string` | Remove tudo que não é `[0-9A-Za-z]` e passa para maiúsculas. `"12.abc.345/01de-35"` → `"12ABC34501DE35"`. É o que vai para o banco. |
| `detect-document-type.ts` | `type DocumentType = 'CPF' \| 'CNPJ_NUMERIC' \| 'CNPJ_ALPHANUMERIC'`; `detectDocumentType(raw): DocumentType \| null` | **Reconhece o modelo pelo formato, sem validar DV**: normaliza; `^\d{11}$` → `CPF`; `^\d{14}$` → `CNPJ_NUMERIC`; `^[0-9A-Z]{12}\d{2}$` com ao menos uma letra → `CNPJ_ALPHANUMERIC`; qualquer outra coisa → `null`. |
| `cpf.ts` | `isValidCpf(raw): boolean`; VO `Cpf` (`parse(raw): Cpf \| null`, `restore(value)`, `value`) | Normaliza; exige `^\d{11}$`; rejeita todos os dígitos iguais (`111.111.111-11`); confere os 2 DVs. |
| `cnpj.ts` (movido) | `isValidCnpj(raw): boolean`; VO `Cnpj` (já existente) | Lógica atual do VO; `isValidCnpj = (raw) => Cnpj.parse(raw) !== null`. Trocar a normalização interna por `normalizeDocument`. |
| `index.ts` | reexporta tudo | — |

`InvalidDocumentError` sai de `tenancy/application/useCases/errors/` para `core/errors/errors/invalid-document-error.ts`, com mensagem genérica (`'Invalid document.'`) e campo `documentType: 'CPF' \| 'CNPJ'`; `tenancy` e `people` usam o mesmo.

### Onde aplica (retrofit)

- **CPF** de `Student` (opcional), `Guardian`, `Teacher`, `Staff` — nos cadastros já existentes (`RegisterStudentUseCase`, `LinkGuardianToStudentUseCase` com responsável novo, `RegisterTeacherUseCase`, `RegisterStaffUseCase`) e nas edições desta ficha: o use case faz `Cpf.parse(input.cpf)`; `null` → `InvalidDocumentError` (`400`); válido → grava `cpf.value` (normalizado) e usa o normalizado no `findByCpf`. Entidades continuam com `cpf: string` (o VO só valida/normaliza na entrada — sem trocar o tipo das props, para não espalhar a mudança por mappers/presenters).
- **CNPJ** de `Group.document`: já validado pelo VO; nada novo além do move.
- Na edição, CPF **não enviado** não é revalidado (um CPF legado inválido não impede editar outros campos); só quando o `cpf` vem no corpo.
- Zod nas bordas HTTP: `cpf: z.string().refine(isValidCpf, 'CPF inválido')` nos controllers de cadastro e edição (feedback imediato; o use case continua sendo a barreira).
- Busca por CPF (D9) normaliza o termo antes de comparar.
- Presenters devolvem o valor normalizado; a máscara é só de exibição, no web.

### Migração dos CPFs já gravados

Na migração desta ficha, antes de qualquer outra coisa:
1. Checagem de colisão: para `students`, `guardians`, `teachers`, `staff`, se dois registros do mesmo `groupId` ficariam com o mesmo CPF normalizado, a migração **aborta** (`RAISE EXCEPTION` listando tabela/ids) — correção manual antes de reaplicar. Não há merge automático de pessoas.
2. `UPDATE <tabela> SET cpf = upper(regexp_replace(cpf, '[^0-9A-Za-z]', '', 'g')) WHERE cpf IS NOT NULL`.
3. CPFs com DV inválido **também são normalizados** (tirar a máscara vale para todos), mas **não bloqueiam** a migração nem são rejeitados: só passam a ser exigidos válidos quando editados. Script `src/scripts/report-invalid-documents.ts` (`pnpm db:report-documents`) lista os inválidos por group para a secretaria corrigir.

### Testes de documentos

Mesmas fixtures nos dois repos: CPF válido `529.982.247-25`; inválidos `529.982.247-26`, `111.111.111-11`, `1234567890`; CNPJ numérico válido `11.222.333/0001-81`; alfanumérico válido `12.ABC.345/01DE-35` (e `12abc34501de35` minúsculo); alfanumérico inválido `12.ABC.345/01DE-36`; `detectDocumentType` para cada modelo e para `null` (`12ABC345`, `529982247AB`). **Factories e specs existentes que usam CPF fictício** (ex.: `'12345678901'` em `register-staff.spec.ts`) passam a usar CPF válido — gerar com um helper `makeValidCpf()` em `test/factories/`.

## Modelo de domínio (`enterprise`)

### `people` — `diceduc-api/src/domain/people/enterprise/entities/`

| Entidade | Tipo | Arquivo | Mudança |
| --- | --- | --- | --- |
| `PersonSchoolLink` | `Entity` | `person-school-link.ts` (novo) | `groupId`, `schoolId`, `personType: 'TEACHER' \| 'STAFF'`, `personId`, `status: 'ACTIVE' \| 'INACTIVE'`, `createdAt`, `updatedAt?`. Métodos `activate()`/`deactivate()` (idempotentes, chamam `touch()`), getter `isActive`. |
| `Teacher` | `Entity` | `teacher.ts` | Remove `schoolId`. Setters `name`, `cpf`, `email`, `phone` (com `touch()`) + `createdAt`, `updatedAt?`. |
| `Staff` | `Entity` | `staff.ts` | Remove `schoolId`. Setters `name`, `cpf`, `email`, `phone`, `role` + `createdAt`, `updatedAt?`. `role` continua sendo o **cargo** (texto livre), distinto do papel de acesso (`RoleName`). |
| `Student` | `AggregateRoot` | `student.ts` | Setters `name`, `birthDate`, `cpf`, `rg`, `birthCertificateNumber`, `address`, `emergencyContacts` (com `touch()`). |

Invariantes:
- No máximo **um** `PersonSchoolLink` por (`personType`, `personId`, `schoolId`), em qualquer status — índice único no banco. Reativar reusa a linha; transferir apaga a linha de origem (D7).
- `Student` na edição = cadastro: ao menos um documento (`cpf`, `rg` ou `birthCertificateNumber`) e ao menos um contato de emergência → `InvalidStudentDataError` (reusado).

### `tenancy` — `diceduc-api/src/domain/tenancy/enterprise/entities/`

- `Group` (`group.ts`): setters `name`, `logoUrl`, `primaryColor`, `dpoName`, `dpoEmail` + `touch()`. `slug`, `type`, `document`, `status` não são editáveis aqui (`slug` está nas URLs; `status` do group é da equipe DICEDUC).
- `School` (`school.ts`): setters `name`, `inepCode`, `address`, `logoUrl`, `primaryColor`, métodos `activate()`/`deactivate()` + `touch()`. `slug` não é editável.
- `Cnpj` sai de `valueObjects/` (vai para `core/documents/`).

### `iam` — `diceduc-api/src/domain/iam/enterprise/entities/valueObjects/role-name.ts`

- Acrescentar `'VICE_PRINCIPAL'` ao union `RoleName`.

## Use cases (`application`)

Todo use case de escrita recebe `actorUserId` (de `@CurrentUser().sub`) e chama `auditLogger.record(...)` no fim, com `previousValue`/`newValue` só dos campos alterados (no-op idempotente não audita). `groupId`/`schoolId` da sessão sempre de `GroupContext.get()`.

### Regra compartilhada de CPF — `diceduc-api/src/domain/people/application/services/can-edit-cpf.ts`

`canEditCpf(userRolesRepository, actorUserId): Promise<boolean>` — `true` se o ator tem `ADMIN`, `PRINCIPAL` ou `VICE_PRINCIPAL` efetivo na sessão (reusa `hasRole` de `iam/application/services/has-role.ts`). Ordem nos três use cases de edição de pessoa, só quando `cpf` vem no input:
1. `Cpf.parse` → `null` → `InvalidDocumentError`.
2. Normalizado igual ao atual → segue sem exigir privilégio (reenviar o mesmo CPF, com ou sem máscara, não é alteração).
3. Diferente e `canEditCpf` falso → `NotAllowedError`.
4. `findByCpf(normalizado)` acha outro registro → `CpfAlreadyInUseError`.

### `tenancy` — `application/useCases/`

| Use case | Arquivo | Entrada | Saída (`Either`) | Regras |
| --- | --- | --- | --- | --- |
| `UpdateGroupUseCase` | `update-group.ts` | `actorUserId`, `name?`, `logoUrl?`, `primaryColor?`, `dpoName?`, `dpoEmail?` | `Either<NotAllowedError \| ResourceNotFoundError, { group }>` | Ator precisa ter `ADMIN`. Group = o da sessão (sem id na entrada). Auditoria `tenancy`/`UPDATE` com `schoolId: null` (ação do group — só `ADMIN` vê). |
| `UpdateSchoolUseCase` | `update-school.ts` | `actorUserId`, `schoolId`, `name?`, `inepCode?`, `address?`, `logoUrl?`, `primaryColor?` | `Either<NotAllowedError \| ResourceNotFoundError, { school }>` | `ADMIN`. Escola de outro group → `ResourceNotFoundError`. Auditoria com `schoolId` = escola editada. |
| `SetSchoolStatusUseCase` | `set-school-status.ts` | `actorUserId`, `schoolId`, `status: 'ACTIVE' \| 'INACTIVE'` | `Either<NotAllowedError \| ResourceNotFoundError \| LastActiveSchoolError, { school }>` | `ADMIN`. Não inativa a **última escola ativa** do group (`LastActiveSchoolError`, `errors/last-active-school-error.ts`) — trancaria o group fora. Mesmo status → idempotente. Auditoria com `schoolId` = escola alterada. Escola inativa já é recusada no login e some do branding (`AuthenticateUseCase`/`GetTenantBrandingUseCase`) — nada novo lá. |

Ports: `SchoolsRepository` + `save(school)`, `countActiveByGroupId(groupId)`; `GroupsRepository` + `save(group)`.

### `people` — `application/useCases/`

| Use case | Arquivo | Entrada | Saída (`Either`) |
| --- | --- | --- | --- |
| `ListStudentsUseCase` | `list-students.ts` | `searchBy?: 'name' \| 'cpf'`, `q?`, `status?: StudentStatus`, `page`, `perPage` | `Either<never, { students: Student[]; total: number }>` |
| `UpdateStudentUseCase` | `update-student.ts` | `actorUserId`, `studentId`, campos editáveis opcionais | `Either<ResourceNotFoundError \| InvalidStudentDataError \| InvalidDocumentError \| NotAllowedError \| CpfAlreadyInUseError, { student }>` |
| `ListTeachersUseCase` | `list-teachers.ts` | `actorUserId`, `scope: 'school' \| 'group'`, `searchBy?: 'name' \| 'cpf'`, `q?`, `status?: 'ACTIVE' \| 'INACTIVE'`, `page`, `perPage` | `Either<NotAllowedError, { teachers: { teacher: Teacher; links: PersonSchoolLink[] }[]; total }>` |
| `UpdateTeacherUseCase` | `update-teacher.ts` | `actorUserId`, `teacherId`, `name?`, `cpf?`, `email?`, `phone?` | `Either<ResourceNotFoundError \| InvalidDocumentError \| NotAllowedError \| CpfAlreadyInUseError, { teacher }>` |
| `SetTeacherStatusUseCase` | `set-teacher-status.ts` | `actorUserId`, `teacherId`, `status: 'ACTIVE' \| 'INACTIVE'` | `Either<ResourceNotFoundError \| TeacherHasActiveAssignmentsError, { link }>` |
| `ListStaffUseCase` | `list-staff.ts` | igual a `ListTeachers`, com `searchBy?: 'name' \| 'cpf' \| 'role'` | `Either<NotAllowedError, { staff: { staff: Staff; links: PersonSchoolLink[] }[]; total }>` |
| `UpdateStaffUseCase` | `update-staff.ts` | `actorUserId`, `staffId`, `name?`, `cpf?`, `email?`, `phone?`, `role?` | igual a `UpdateTeacher` |
| `SetStaffStatusUseCase` | `set-staff-status.ts` | `actorUserId`, `staffId`, `status` | `Either<ResourceNotFoundError, { link }>` |
| `TransferPersonUseCase` | `transfer-person.ts` | `actorUserId`, `personType: 'TEACHER' \| 'STAFF'`, `personId`, `fromSchoolId`, `toSchoolId` | `Either<NotAllowedError \| ResourceNotFoundError \| SameSchoolTransferError \| PersonNotActiveInSchoolError \| AlreadyLinkedToSchoolError \| TeacherHasActiveAssignmentsError, { to: PersonSchoolLink }>` |

Erros novos (`useCases/errors/`, pasta plana): `teacher-has-active-assignments-error.ts` (carrega `scheduleSlotIds: string[]`, devolvidos no corpo do `409`), `same-school-transfer-error.ts`, `person-not-active-in-school-error.ts`, `already-linked-to-school-error.ts`.

#### Listagens e busca (D9)

- **Campo de busca explícito**: `searchBy` diz em qual campo `q` é procurado — sem adivinhar pelo formato do texto. `name` → `contains`, case-insensitive (default quando `q` vem sem `searchBy`); `cpf` → `normalizeDocument(q)` e igualdade exata; `role` (só funcionários) → `contains` no cargo, case-insensitive. `q` vazio/ausente → sem filtro. `searchBy` inválido para a entidade → `400` (Zod).
- **Acesso às listagens de professores/funcionários é só de quem é equipe**: na matriz padrão `GUARDIAN` e `STUDENT` têm `people` VIEW (para ver o próprio filho), então só `@RequirePermission('people','VIEW')` deixaria um responsável listar CPF, e-mail e telefone da equipe. `ListTeachersUseCase`/`ListStaffUseCase` devolvem `NotAllowedError` (→ 403) quando a sessão é restrita por vínculo (`GroupContext.allowedStudentIds !== null`, o sinal que o `GroupScopeGuard` já usa para "só responsável/aluno"). `GET /students` não precisa disso: a tenant-scope extension já restringe a listagem aos `allowedStudentIds` (responsável vê só os filhos).
- Ordenação por `name` asc. Paginação: `page` ≥ 1 (default 1), `perPage` 1–100 (default 20). Primeiro endpoint paginado da API — o envelope `{ <itens>, total }` vira o padrão.
- `status` de aluno: sem filtro → todos os status (D13).
- `status` de professor/funcionário é o **status do vínculo**:
  - `scope: 'school'` (default, qualquer um com `people` VIEW): pessoas com vínculo na escola da sessão no `status` pedido (default `ACTIVE`); `links` traz só o vínculo desta escola.
  - `scope: 'group'` (D8, só `ADMIN` — senão `NotAllowedError`): todas as pessoas do group; `status` filtra quem tem ao menos um vínculo naquele status; `links` traz todos os vínculos da pessoa (via `raw`, `groupId` manual), para o admin ver onde cada um está e escolher a origem da transferência.
- `ponytail:` resolve ids pelos vínculos e faz `id IN (...)` no `findMany` de pessoas; teto = escola/grupo com milhares de professores — trocar por relação Prisma/JOIN se aparecer em profiling.

#### Edição de pessoa

`UpdateStudent`/`UpdateTeacher`/`UpdateStaff`: pessoa inexistente no tenant **ou** (professor/funcionário) sem vínculo (qualquer status) na escola da sessão → `ResourceNotFoundError`. Aplica só os campos enviados; CPF pela regra compartilhada. Auditoria `people`/`UPDATE`. Aluno em qualquer status pode ser editado (corrigir cadastro de transferido/formado é caso real).

#### Inativar / reativar (D2, D6)

`SetTeacherStatusUseCase` (o de staff é igual, sem o passo 2):
- `INACTIVE`:
  1. Vínculo na escola da sessão; sem vínculo → `ResourceNotFoundError`. Já `INACTIVE` → idempotente.
  2. `ScheduleSlotsRepository.findActiveByTeacherId(teacherId, today)` (escopado à escola da sessão; vigente = `effectiveFrom <= today` e `effectiveUntil` nulo ou `>= today`). Algum → `TeacherHasActiveAssignmentsError(ids)`.
  3. `link.deactivate()` e salva. **Não remove `UserRole` nem mexe em `User.status`** (D6). O bloqueio de login vem da regra de vínculo (ver "Login de professor/funcionário"): inativo em todas as escolas → não loga em nenhuma.
  4. Auditoria `people`/`UPDATE` com `{ schoolId, status }`.
- `ACTIVE`: exige vínculo existente na escola da sessão (`INACTIVE`) → `link.activate()`. Sem vínculo → `ResourceNotFoundError` (entrar numa escola nova é transferência ou U06). Como os papéis nunca foram removidos, a pessoa volta com os mesmos papéis.

**D6 vale também para a conta**: `SetUserStatusUseCase` (F1-E10, `PATCH /users/:userId/status`) já não remove papéis — registrar no teste que desativar e reativar a conta preserva todos os `UserRole`. Nenhum fluxo desta ficha remove papel, exceto `SetUserSchoolRolesUseCase` (ação explícita de despromoção).

#### Transferência (D7, D8)

`TransferPersonUseCase` — origem explícita, não depende da escola da sessão:
1. Ator precisa ter `ADMIN` → senão `NotAllowedError`.
2. `fromSchoolId === toSchoolId` → `SameSchoolTransferError`.
3. Pessoa inexistente no group; `fromSchoolId`/`toSchoolId` inexistentes ou de outro group; ou destino `INACTIVE` → `ResourceNotFoundError`. (Origem inativa é permitida: é justamente quando se tira gente de uma escola que vai fechar.)
4. Vínculo de origem (`findInSchool(personType, personId, fromSchoolId)`, `raw`) inexistente → `ResourceNotFoundError`; `INACTIVE` → `PersonNotActiveInSchoolError` (reative antes, ou o admin decide que não é transferência).
5. Vínculo no destino `ACTIVE` → `AlreadyLinkedToSchoolError`.
6. Professor: `ScheduleSlotsRepository.findActiveByTeacherInSchool(teacherId, fromSchoolId, today)` (`raw`) → algum → `TeacherHasActiveAssignmentsError(ids)`.
7. `PersonSchoolLinksRepository.transfer({ personType, personId, fromSchoolId, toSchoolId })`, numa transação `prisma.raw.$transaction`: **apaga** o vínculo de origem; no destino, se existe vínculo `INACTIVE` (a pessoa já esteve lá) reativa, senão cria `ACTIVE`.
8. Se a pessoa tem conta (`UsersRepository.findByPerson`): `UserRolesRepository.moveSchoolRoles(userId, fromSchoolId, toSchoolId)` — os papéis da origem passam a valer no destino (D6: a pessoa mantém o papel em que foi registrada/promovida), sem duplicar papel que já exista no destino. `ponytail:` passos 7 e 8 não estão na mesma transação (repositórios de contextos diferentes); se o 8 falhar, os papéis ficam presos à origem sem vínculo — não dão acesso (login exige vínculo) e o admin corrige pela U06. Unificar com unit-of-work se acontecer.
9. Auditoria `people`/`UPDATE`, `entityId = personId`, `previousValue: { schoolId: fromSchoolId }`, `newValue: { schoolId: toSchoolId }`, gravada **duas vezes** — uma com `schoolId = fromSchoolId` e outra com `schoolId = toSchoolId` (ver Auditoria, D11) — para que a direção de cada uma das duas escolas veja a movimentação. **É o único registro da passagem pela escola de origem** (D7). Horários, frequências e notas lançados na origem continuam apontando para o mesmo `teacherId` (não mudam).

Ports (`application/repositories/`):
- `PersonSchoolLinksRepository` (novo): `create(link)` (escola da sessão), `save(link)`, `findInSession(personType, personId)` (escola da sessão, escopado), `findInSchool(personType, personId, schoolId)` (`raw`), `findAllByPerson(personType, personId)` (`raw`, todas as escolas do group), `hasActiveInGroup(personType, personId)` (`raw`, usado no login), `createInSchool(link)` (`raw`), `transfer({...})` (`raw`, transação), `findPersonIds({ personType, scope, status })`.
- `StudentsRepository`: + `findMany({ searchBy, q, status, page, perPage }): Promise<{ students; total }>`.
- `TeachersRepository` / `StaffRepository`: + `save`, `findManyByIds({ ids, searchBy, q, page, perPage }): Promise<{ items; total }>`.
- `ScheduleSlotsRepository` (`academic`): + `findActiveByTeacherId(teacherId, at)` (escopado) e `findActiveByTeacherInSchool(teacherId, schoolId, at)` (`raw`).
- `UserRolesRepository` (`iam`): + `findByUserAndSchool(userId, schoolId)`, `replaceSchoolRoles(userId, schoolId, roleIds)`, `moveSchoolRoles(userId, fromSchoolId, toSchoolId)`, `hasGroupWideRole(userId)` — `raw` com `groupId` manual, como o resto do repositório.
- `UsersRepository` (`iam`): + `findByPerson(personType, personId)`.

### `academic` — horários (D5)

Professor só recebe horário em escola onde tem vínculo `ACTIVE`:

- `CreateScheduleSlotUseCase` e `UpdateScheduleSlotUseCase` (quando `teacherId` muda): antes das checagens de conflito, `TeachersRepository.findById(teacherId)` (group) + `PersonSchoolLinksRepository.findInSession('TEACHER', teacherId)`; professor inexistente, sem vínculo ou vínculo `INACTIVE` → `TeacherNotLinkedToSchoolError` (`academic/application/useCases/errors/teacher-not-linked-to-school-error.ts`) → `400` nos controllers `create-schedule-slot`/`update-schedule-slot`. O comentário atual "subjectId/teacherId/roomId are opaque references" em `create-schedule-slot.ts` deixa de valer para `teacherId` — atualizar.
- Junto com D2 (inativar/transferir bloqueiam enquanto houver horário vigente), isso fecha o invariante: **nenhum horário vigente aponta para professor sem vínculo ativo na escola do horário**.
- Dados existentes: a migração não corrige nada, mas `pnpm db:report-documents` (mesmo script, seção extra) lista `ScheduleSlot` vigentes cujo professor não tem vínculo na escola do slot (só aconteceria se o `schoolId` do professor divergisse do slot antes desta ficha).
- Web: o campo de professor em `ScheduleSlotForm.tsx` deixa de aceitar id digitado e vira um select com busca alimentado por `GET /teachers?status=ACTIVE&searchBy=name&q=` (só professores ativos desta escola). Mesma troca em `TeacherScheduleSearch.tsx`.

### `iam` — `application/useCases/`

| Use case | Arquivo | Entrada | Saída (`Either`) |
| --- | --- | --- | --- |
| `SetUserSchoolRolesUseCase` | `set-user-school-roles.ts` | `actorUserId`, `userId`, `schoolId`, `roleNames: RoleName[]` | `Either<NotAllowedError \| ResourceNotFoundError, { roles: Role[] }>` |

| `GetUserSchoolRolesUseCase` | `get-user-school-roles.ts` | `userId`, `schoolId` | `Either<ResourceNotFoundError, { roles: RoleName[] }>` |

`GetUserSchoolRolesUseCase` existe porque o `PUT` abaixo **substitui** o conjunto: a tela precisa dos papéis atuais para marcar os checkboxes, senão salvar apagaria em silêncio papéis que a pessoa já tem naquela escola. Devolve só os papéis **restritos àquela escola** (`UserRole.schoolId = schoolId`), nunca os group-wide (`ADMIN`, ou papel sem escola). Usuário inexistente no group ou escola inexistente/de outro group → `ResourceNotFoundError`. Não audita (leitura).

`SetUserSchoolRolesUseCase` cobre U06 inteiro (atribuir, promover e despromover = substituir o conjunto de papéis daquela escola):
1. `actorUserId === userId` → `NotAllowedError` (ninguém mexe nos próprios papéis — F1-E09).
2. `roleNames` inclui `ADMIN` → `NotAllowedError` (`ADMIN` é sempre group-wide; continua em `POST /users/:userId/roles`).
3. Conjunto **atual ou novo** contém `PRINCIPAL` ou `VICE_PRINCIPAL` e o ator não é `ADMIN` → `NotAllowedError` (promover **e** despromover).
4. Usuário inexistente no group, escola inexistente/de outro group/inativa, ou `RoleName` sem `Role` provisionado → `ResourceNotFoundError`.
5. Se `user.person` é `TEACHER`/`STAFF`, `roleNames` não é vazio e **não existe** vínculo nessa escola → cria vínculo `ACTIVE` (`createInSchool`). É assim que a pessoa passa a atuar numa segunda escola. Vínculo existente `INACTIVE` continua inativo (reativar é explícito, U03/U04). Lista vazia não mexe no vínculo.
6. `replaceSchoolRoles` e auditoria `iam`/`UPDATE` com `schoolId` = escola dos papéis (não a da sessão), `previousValue: { schoolId, roles }` / `newValue: { schoolId, roles }`.

Também editar:
- `AssignRoleToUserUseCase`: `isPrivileged` inclui `VICE_PRINCIPAL`.
- `ProvisionGroupRolesUseCase`: `DEFAULT_ROLE_PERMISSIONS.VICE_PRINCIPAL = MODULES.map(both)`. Idempotente: `pnpm db:provision-roles` depois do deploy cria o papel nos groups existentes.
- `AuthenticateUseCase` / `RefreshSessionUseCase`: regra de vínculo (seção Multi-tenancy).
- `GetMeUseCase` (D10): devolve também `access: { roles: RoleName[]; permissions: Permission[] }` — os **efetivos da sessão** (`findEffectiveRoles({ groupId, userId, schoolId })`, mesma busca do `PermissionsGuard`), com `permissions` = união das permissões desses papéis (actions mescladas por módulo). `MePresenter` ganha o campo.
- `GetTeacherScheduleUseCase` (`academic`): checa vínculo na escola da sessão.
- `CreateUserAccountUseCase` (F1-E10): hoje `findPerson` busca `Teacher`/`Staff` por id, que passa a ser group-level. Para `personType` `TEACHER`/`STAFF`, exige também vínculo (qualquer status) na escola da sessão — senão `ResourceNotFoundError`, como hoje para pessoa inexistente. Evita a secretaria da escola A criar conta para professor que só existe na B.
- `ListMyAccessibleSchoolsUseCase`: filtro por vínculo (seção Multi-tenancy).

## Auditoria (D11)

Hoje (F1-E09) a trilha é group-wide para qualquer um com `iam` VIEW — a secretaria de uma escola lê as ações de todas as escolas do group — e o `schoolId` gravado é sempre o da sessão, mesmo quando a ação atinge outra escola. Esta ficha corrige as duas coisas.

### Quem vê o quê

| Quem consulta (`GET /audit-logs`) | Vê |
| --- | --- |
| `ADMIN` (group-wide) | Todos os logs do **próprio** group (`groupId` da sessão), de todas as escolas e os de nível de group (`schoolId: null`). Nunca de outro group — o filtro de `groupId` já existe e passa a ter e2e próprio. |
| Qualquer outro com `iam` VIEW (`PRINCIPAL`, `VICE_PRINCIPAL`, `SECRETARY`…) | Só logs com `schoolId` = escola da sessão. Logs de nível de group (`schoolId: null`) e de outras escolas ficam de fora, mesmo que o usuário tenha papel em outra escola — para ver a outra, loga nela. |

- `GetAuditTrailUseCase` passa a receber `actorUserId`; se `hasRole(actorUserId, 'ADMIN')` → sem filtro de escola; senão → `schoolId = GroupContext.schoolId`. A decisão é do use case, não do controller nem do web.
- `AuditLogsRepository.findMany` ganha `schoolId?: string` (continua `raw` com `groupId` manual — o comentário do repositório que diz "the trail is group-wide" é reescrito: `schoolId` passa a ser escopo para não-admin).
- O filtro `userId` da query continua existindo; para não-admin ele só busca dentro da própria escola **e ignora logs `GROUP_ADMIN`** (senão filtrar pelo id de um admin revelaria quais ações são dele, contornando o "Admin do grupo").

### `schoolId` certo em cada log

- `AuditEntry` (`core/audit/audit-logger.ts`) ganha `schoolId?: string | null`: ausente → escola da sessão (comportamento atual, todos os use cases existentes continuam iguais); string → aquela escola; `null` → ação de nível de group.
- Usos nesta ficha: `UpdateGroup` → `null`; `UpdateSchool`/`SetSchoolStatus` → escola alterada; `SetUserSchoolRoles` → escola dos papéis; `TransferPerson` → dois registros, origem e destino. `AssignRoleToUserUseCase` (F1-E09) passa a mandar o `schoolId` do papel atribuído (`null` para papel group-wide).

### Ator "Admin do grupo"

- `AuditLog` ganha `actorKind: 'GROUP_ADMIN' | 'USER'`, definido **no momento da gravação** por `PersistentAuditLogger` (passa a injetar `UserRolesRepository` e usar `hasRole`): o ator tem papel `ADMIN` efetivo → `GROUP_ADMIN`; senão `USER`. É snapshot (se o papel mudar depois, o log antigo não muda).
- `userId` **continua gravado** em todo log (responsabilização/LGPD — a trilha precisa provar quem fez), mas `AuditLogPresenter` **não expõe** `userId` quando `actorKind = 'GROUP_ADMIN'`: devolve `actor: { kind: 'GROUP_ADMIN' }`; para `USER`, `actor: { kind: 'USER', userId }` (como hoje). O web mostra "Admin do grupo" na coluna Usuário.
- Logs existentes: migração adiciona `actorKind` com default `USER` e faz backfill `GROUP_ADMIN` para os logs cujo `userId` tem hoje `UserRole` `ADMIN` (aproximação — não havia snapshot antes; anotar no PR).

### Filtro e exibição de módulo (web)

- `features/iam/audit-modules.ts` (novo): mapa código → rótulo — `people` "Cadastros", `academic` "Acadêmico", `attendance` "Frequência", `assessment` "Notas", `finance` "Financeiro", `reporting` "Relatórios", `iam` "Acessos e perfis", `tenancy` "Grupo e escolas".
- `admin/audit/page.tsx`: o `<Input name="module">` vira `<Select>` com "Todos" + esses rótulos (envia o código). `AuditLogTable.tsx`: coluna Módulo mostra o rótulo (código desconhecido → o próprio código, para não sumir nada).
- API: `get-audit-trail.controller.ts` valida `module` com `z.enum([...códigos])` (código fora da lista → 400).
- Sem coluna nova de escola na tabela: cada um só vê o próprio escopo.

## Persistência (`infra/database/prisma`)

`diceduc-api/prisma/schema.prisma`:

```prisma
enum RoleName { ... VICE_PRINCIPAL }

enum SchoolPersonType {
  TEACHER
  STAFF
}

enum PersonSchoolLinkStatus {
  ACTIVE
  INACTIVE
}

model PersonSchoolLink {
  id         String                 @id
  groupId    String
  schoolId   String
  personType SchoolPersonType
  personId   String
  status     PersonSchoolLinkStatus @default(ACTIVE)
  createdAt  DateTime               @default(now())
  updatedAt  DateTime?

  @@unique([personType, personId, schoolId])
  @@index([groupId])
  @@index([schoolId])
  @@map("person_school_links")
}
```

- `Teacher`/`Staff`: remover `schoolId`; adicionar `createdAt DateTime @default(now())` e `updatedAt DateTime?`.
- `AuditLog`: + `actorKind AuditActorKind @default(USER)` (enum `GROUP_ADMIN | USER`) e `@@index([groupId, schoolId, occurredAt])`.
- **Migrações** (uma por fatia da API; `ALTER TYPE ... ADD VALUE` não pode dividir transação com quem usa o valor novo). Fatia da fundação: enum `VICE_PRINCIPAL`, `actorKind` em `audit_logs` + backfill + índice (seção Auditoria). Fatia do vínculo, **nesta ordem, sem `COMMIT` explícito** (a colisão aborta tudo): (1) checagem de colisão de CPF normalizado por `groupId` nas 4 tabelas — `RAISE EXCEPTION` citando a tabela e os ids — e normalização (seção Documentos); (2) enums e tabela `person_school_links` + índices; (3) `INSERT ... SELECT` um vínculo `ACTIVE` por linha de `teachers`/`staff` a partir do `schoolId` atual (id `gen_random_uuid()::text`); (4) `DROP COLUMN "schoolId"` de `teachers` e `staff` e `createdAt`/`updatedAt` nelas. Sem perda de dado.
- Repositórios: `prisma-person-school-links-repository.ts` (novo); editar `prisma-students-repository.ts`, `prisma-guardians-repository.ts` (busca por CPF normalizado), `prisma-teachers-repository.ts`, `prisma-staff-repository.ts` (tirar `raw` do `findByCpf`), `prisma-schedule-slots-repository.ts`, `prisma-user-roles-repository.ts`, `prisma-users-repository.ts`, `prisma-schools-repository.ts`, `prisma-groups-repository.ts`.
- Mappers: `person-school-link-mapper.ts` (novo); teacher/staff sem `schoolId`; `group-mapper.ts` importa `Cnpj` do novo caminho.

## HTTP (`infra/http`)

Schemas Zod inline por controller (padrão do repo); `addressSchema` de `controllers/schemas.ts` reusado. Novo em `controllers/schemas.ts`: `paginationQuerySchema` (`page`, `perPage` com `z.coerce.number()`) e `cpfSchema` (`z.string().refine(isValidCpf, 'CPF inválido')`).

| Rota | Controller | Permissão | Erro → status |
| --- | --- | --- | --- |
| `PATCH /group` | `update-group.controller.ts` | `iam` EDIT + `ADMIN` no use case | `NotAllowed` 403 |
| `PATCH /schools/:schoolId` | `update-school.controller.ts` | `iam` EDIT + `ADMIN` | 403 / `ResourceNotFound` 404 |
| `PATCH /schools/:schoolId/status` | `set-school-status.controller.ts` | `iam` EDIT + `ADMIN` | 403 / 404 / `LastActiveSchool` 409 |
| `GET /students` | `list-students.controller.ts` | `people` VIEW | — |
| `PATCH /students/:studentId` | `update-student.controller.ts` | `people` EDIT | 404 / `InvalidStudentData` 400 / `InvalidDocument` 400 / `NotAllowed` 403 / `CpfAlreadyInUse` 409 |
| `GET /teachers` | `list-teachers.controller.ts` | `people` VIEW + sessão de equipe; `ADMIN` se `scope=group` | 403 |
| `PATCH /teachers/:teacherId` | `update-teacher.controller.ts` | `people` EDIT | 404 / 400 / 403 / 409 |
| `PATCH /teachers/:teacherId/status` | `set-teacher-status.controller.ts` | `people` EDIT | 404 / `TeacherHasActiveAssignments` 409 (`{ message, scheduleSlotIds }`) |
| `POST /teachers/:teacherId/transfer` | `transfer-teacher.controller.ts` | `people` EDIT + `ADMIN` | 403 / 404 / `SameSchoolTransfer` 400 / `PersonNotActiveInSchool` 409 / `AlreadyLinkedToSchool` 409 / `TeacherHasActiveAssignments` 409 |
| `GET /staff` | `list-staff.controller.ts` | `people` VIEW + sessão de equipe; `ADMIN` se `scope=group` | 403 |
| `PATCH /staff/:staffId` | `update-staff.controller.ts` | `people` EDIT | 404 / 400 / 403 / 409 |
| `PATCH /staff/:staffId/status` | `set-staff-status.controller.ts` | `people` EDIT | 404 |
| `POST /staff/:staffId/transfer` | `transfer-staff.controller.ts` | `people` EDIT + `ADMIN` | igual ao de professor, sem horários |
| `GET /users/:userId/schools/:schoolId/roles` | `get-user-school-roles.controller.ts` | `iam` VIEW | 404 — resposta `{ roles: RoleName[] }` |
| `PUT /users/:userId/schools/:schoolId/roles` | `set-user-school-roles.controller.ts` | `iam` EDIT (+ anti-escalada no use case) | 403 / 404 |
| `GET /me` (editar) | `get-me.controller.ts` | sessão válida | — (resposta ganha `access`) |
| `GET /audit-logs` (editar) | `get-audit-trail.controller.ts` | `iam` VIEW (escopo decidido no use case, D11) | `module` fora da lista → 400 |

- **`code` estável no corpo dos erros de negócio** (mesmo padrão de `PASSWORD_CHANGE_REQUIRED` em `authenticate.controller.ts`: `{ message, code }`), porque vários erros compartilham o mesmo status e o web precisa distingui-los (`ApiError.code`):

  | `code` | Status | Origem |
  | --- | --- | --- |
  | `INVALID_DOCUMENT` | 400 | `InvalidDocumentError` (CPF/CNPJ com DV inválido) |
  | `SAME_SCHOOL_TRANSFER` | 400 | `SameSchoolTransferError` |
  | `TEACHER_NOT_LINKED_TO_SCHOOL` | 400 | `TeacherNotLinkedToSchoolError` (horário) |
  | `CPF_EDIT_NOT_ALLOWED` | 403 | `NotAllowedError` dos use cases `UpdateStudent/Teacher/Staff` (única causa: CPF sem privilégio) |
  | `CPF_ALREADY_IN_USE` | 409 | `CpfAlreadyInUseError` |
  | `TEACHER_HAS_ACTIVE_ASSIGNMENTS` | 409 | `TeacherHasActiveAssignmentsError` (corpo também traz `scheduleSlotIds: string[]`) |
  | `PERSON_NOT_ACTIVE_IN_SCHOOL` | 409 | `PersonNotActiveInSchoolError` |
  | `ALREADY_LINKED_TO_SCHOOL` | 409 | `AlreadyLinkedToSchoolError` |
  | `LAST_ACTIVE_SCHOOL` | 409 | `LastActiveSchoolError` |

- Query das listagens: `{ searchBy?, q?, status?, page?, perPage? }` (+ `scope?` em teachers/staff). Resposta `{ students, total }` / `{ teachers, total }` / `{ staff, total }`; item de professor/funcionário = presenter + `schools: { schoolId, schoolName, status }[]` (a partir de `links`; `schoolName` resolvido pelo use case com uma busca de escolas do group — `SchoolsRepository.findManyByGroupId`, já usado por `ListGroupSchools` — e não uma busca por item).
- Corpo de `PATCH` de pessoa: campos opcionais, `z.object(...).strict()` (campo desconhecido → 400 — impede mandar `schoolId`/`groupId`), ao menos um campo (`refine`), `cpf` com `cpfSchema`.
- Transferência: corpo `{ fromSchoolId: string, toSchoolId: string }`. Os dois controllers chamam `TransferPersonUseCase` com `personType` fixo.
- Papéis por escola: corpo `{ roleNames: RoleName[] }` (pode ser vazio; sem duplicatas).
- Retrofit Zod: `register-student`, `register-teacher`, `register-staff`, `link-guardian-to-student` passam a usar `cpfSchema`; seus use cases normalizam e validam (seção Documentos). `register-group` mantém o `Cnpj` VO (só muda o import).
- Presenters reusados: `StudentPresenter`, `TeacherPresenter`, `StaffPresenter`, `SchoolPresenter`, `GroupPresenter`, `RolePresenter`, `MePresenter` (+ `access`). `TeacherPresenter`/`StaffPresenter` deixam de expor `schoolId`.
- `iam` EDIT nas rotas de tenancy segue a matriz atual; quem decide de fato é a checagem de `ADMIN` no use case — evita criar módulo `tenancy` na matriz de permissões só para isso.

## Frontend (`diceduc-web`)

Rotas relativas a `app/[group]/[school]/`, seguindo `arquitetura-frontend.md` e `design-system.md`.

### Controle de acesso no web (D10)

O web passa a esconder o que o usuário não pode usar. **A API continua sendo a barreira real** (`PermissionsGuard` + checagens de papel nos use cases); o web só evita mostrar tela, item de menu, coluna, filtro ou botão que daria `403`.

- **Fonte**: `session.access` (de `GET /me`, `getSession()` já é `cache()`d — sem request extra).
- `shared/auth/permissions.ts` (novo, puro, testável): `can(access, module, action): boolean` e `hasAnyRole(access, roles: RoleName[]): boolean`. Tipos `RoleName`/`Permission` espelhados da API.
- `shared/auth/require-access.ts` (novo, `server-only`): `requireAccess(group, school, rule)` com `rule = { permission?: [module, action]; roles?: RoleName[] }` — sem sessão → login; sem acesso → `notFound()` (não revela que a tela existe). Chamado no topo de **cada `page.tsx` interna** (mesmo motivo do `requireAudience`: layout não re-renderiza entre páginas irmãs). Convive com `requireAudience` (área do portal), não o substitui.
- `AppSidebar`/`NavMain`: `NavItem` ganha `access?: rule`; itens (e grupos que ficam vazios) sem acesso são filtrados. `AppSidebar` recebe `access` do layout.
- Ações dentro das telas (botões Cadastrar/Editar/Inativar/Transferir/Papéis, colunas de ação, toggle "Todas as escolas") renderizam só com a permissão/papel correspondente. Campo CPF na edição: desabilitado, com dica "Só direção, vice-direção ou admin do grupo alteram CPF", quando `!hasAnyRole(access, ['ADMIN','PRINCIPAL','VICE_PRINCIPAL'])`; o `403` da API continua tratado como fallback.
- `apenas leitura`: quem tem VIEW sem EDIT vê a listagem sem as ações.

**Mapa tela → regra** (retrofit em todas as páginas internas existentes + novas desta ficha; portais `guardian/*`, `teacher/*`, `student/*` continuam só com `requireAudience`; `my-account` e `privacy` só exigem sessão):

| Rota | Regra para ver | Ações que exigem mais |
| --- | --- | --- |
| `/` (início interno) | sessão | — |
| `admin/schools` | papel `ADMIN` | — (todas as ações são do admin) |
| `admin/group` (nova) | papel `ADMIN` | — |
| `admin/users` | `iam` VIEW | criar/resetar/status/papéis: `iam` EDIT |
| `admin/roles` | `iam` VIEW | editar permissões: papel `ADMIN` |
| `admin/audit` | `iam` VIEW | — |
| `records/students`, `records/students/[studentId]` | `people` VIEW | editar/status/vincular responsável: `people` EDIT |
| `records/students/new` | `people` EDIT | — |
| `records/teachers`, `records/staff` | `people` VIEW | cadastrar/editar/inativar: `people` EDIT; transferir e "Todas as escolas": papel `ADMIN` |
| `records/structure` | `academic` VIEW | criar: `academic` EDIT |
| `enrollments/new`, `enrollments/[studentId]/renewal`, `enrollments/promotion-rules` | `academic` EDIT | — |
| `attendance`, `attendance/below-threshold` | `attendance` VIEW | — |
| `attendance/class-groups/[classGroupId]/roll-call` | `attendance` EDIT | — |
| `schedules`, `schedules/class-groups/[classGroupId]`, `schedules/my-schedule` | `academic` VIEW | criar/editar/excluir horário: `academic` EDIT |
| `grades`, `grades/[studentId]/report-card` | `assessment` VIEW | — |
| `grades/class-groups/[classGroupId]/entry`, `grades/formulas` | `assessment` EDIT | — |
| `finance`, `finance/delinquency`, `finance/students/[studentId]` | `finance` VIEW | registrar pagamento/vincular plano: `finance` EDIT |
| `finance/plans` | `finance` VIEW | criar plano: `finance` EDIT |
| `reports`, `reports/school-census` | `reporting` VIEW | — |

A regra de cada linha replica o `@RequirePermission` (ou a checagem de papel) do endpoint que a tela consome — ao implementar, conferir controller a controller; divergência entre tela e endpoint é bug.

### Telas desta ficha

- `admin/schools/page.tsx` — deixa de ser só leitura: "Editar" por linha (`EditSchoolDialog`) e "Inativar/Reativar" (confirmação; `409` da última escola ativa vira mensagem inline). Atualizar o comentário do topo.
- `admin/group/page.tsx` (nova) — `GroupForm` (nome, logo URL, cor, DPO nome/e-mail). Item "Grupo" no menu (regra `ADMIN`).
- `records/students/page.tsx` — troca o `StudentSearch` (abrir por ID, marcado `ponytail:`) por `StudentsTable`: **select "Buscar por" (Nome | CPF)** + campo de busca (debounce; em CPF aceita com ou sem máscara), filtro de status, paginação; linha abre `records/students/[studentId]`. **Apagar** `StudentSearch.tsx`.
- `records/students/[studentId]/page.tsx` — "Editar" abre `EditStudentForm` (reusa `RegisterStudentForm`/schema em modo edição, sem duplicar). Inativação continua no `UpdateStudentStatusForm`.
- `records/teachers/page.tsx` e `records/staff/page.tsx` — hoje só cadastram: acrescentar `TeachersTable`/`StaffTable` com **select "Buscar por"** (Nome | CPF; em funcionários também Função), filtro Ativos/Inativos, paginação e colunas de escolas do vínculo. Ações por linha: Editar (`EditPersonDialog`), Inativar/Reativar, Transferir (`TransferPersonDialog`). Para `ADMIN`: toggle "Todas as escolas" (`scope=group`). Nesse modo, Editar e Inativar/Reativar só aparecem nas pessoas com vínculo na escola da sessão (as rotas de edição/status são escopadas à sessão e dariam `404`); Transferir aparece para todas.
  - `TransferPersonDialog`: select **Origem** (escolas onde a pessoa tem vínculo `ACTIVE`, vindas de `schools` do item; default = escola atual se for uma delas) e select **Destino** (escolas ativas do grupo via `GET /schools`, menos a origem). Assim o admin transfere de qualquer escola sem trocar de sessão (D8).
  - `409 TeacherHasActiveAssignments`: "Reatribua os horários antes de concluir" + link para `schedules` (F1-E05).
- Papéis por escola: em `admin/users/page.tsx`, ação "Papéis por escola" (`SchoolRolesForm`): escolhe a escola, carrega os papéis atuais (`GET /users/:userId/schools/:schoolId/roles`), marca/desmarca (checkbox, sem `ADMIN`) e salva com `PUT`. Rótulo de `VICE_PRINCIPAL` = "Vice-direção" no mapa de rótulos de papel existente. Checkbox de `PRINCIPAL`/`VICE_PRINCIPAL` só habilitado para `ADMIN` (para os demais fica travado no valor atual: a API recusa mudá-lo).
- Documentos: `shared/lib/documents.ts` (novo) — **espelho** de `core/documents` da API (repos independentes, sem pacote compartilhado): `normalizeDocument`, `detectDocumentType`, `isValidCpf`, `isValidCnpj`, `formatCpf` (`000.000.000-00`), `formatCnpj` (`XX.XXX.XXX/XXXX-XX`, aceita letras), `formatDocument` (decide pelo `detectDocumentType`). Usado nos schemas Zod dos formulários (cadastro e edição), na máscara dos inputs e na exibição de tabelas/detalhes. Mesmas fixtures de teste da API.
- Horários: `ScheduleSlotForm.tsx`/`TeacherScheduleSearch.tsx` com select de professor (seção D5).
- Arquivos: `features/people/api/{students,teachers,staff}.ts` (+ `list*`, `update*`, `set*Status`, `transfer*`), `features/people/schemas/*`, `features/people/components/{StudentsTable,EditStudentForm,TeachersTable,StaffTable,EditPersonDialog,TransferPersonDialog,SearchBySelect}.tsx`, `features/tenancy/api/tenancy.ts` (+ `updateGroup`, `updateSchool`, `setSchoolStatus`), `features/tenancy/components/{GroupForm,EditSchoolDialog}.tsx`, `features/iam/api/iam.ts` (+ `setUserSchoolRoles`), `features/iam/components/SchoolRolesDialog.tsx`, `shared/auth/{permissions,require-access}.ts`, `shared/lib/documents.ts`. Mutations via server actions (`features/*/actions.ts`, padrão atual).
- Estados de UI: loading (skeleton de tabela), vazio ("Nenhum professor encontrado"), erro de rede, e os 400/403/409 de negócio inline.

## Arquivos a criar/editar (checklist)

**API — core**
- [ ] `src/core/documents/{normalize-document,detect-document-type,cpf,cnpj,index}.ts` (+ `.spec.ts`); `cnpj.ts` movido de `domain/tenancy/enterprise/entities/valueObjects/`
- [ ] `src/core/errors/errors/invalid-document-error.ts` (movido de `tenancy`)
- [ ] `src/core/audit/audit-logger.ts` (`schoolId?` no `AuditEntry`)

**API — domínio**
- [ ] `src/domain/people/enterprise/entities/person-school-link.ts` (novo); `{teacher,staff,student}.ts` (editar)
- [ ] `src/domain/tenancy/enterprise/entities/{group,school}.ts` (editar); imports de `Cnpj`/`InvalidDocumentError` atualizados em `tenancy`
- [ ] `src/domain/iam/enterprise/entities/valueObjects/role-name.ts` (+ `VICE_PRINCIPAL`)
- [ ] `src/domain/people/application/services/can-edit-cpf.ts`
- [ ] `src/domain/people/application/useCases/{list-students,update-student,list-teachers,update-teacher,set-teacher-status,list-staff,update-staff,set-staff-status,transfer-person}.ts` (+ `.spec.ts`)
- [ ] `src/domain/people/application/useCases/errors/{teacher-has-active-assignments,same-school-transfer,person-not-active-in-school,already-linked-to-school}-error.ts`
- [ ] `src/domain/people/application/useCases/{register-student,register-teacher,register-staff,link-guardian-to-student}.ts` (editar: CPF validado/normalizado; teacher/staff criam `PersonSchoolLink`)
- [ ] `src/domain/people/application/repositories/person-school-links-repository.ts` (novo); `students`/`teachers`/`staff`/`guardians` (editar)
- [ ] `src/domain/tenancy/application/useCases/{update-group,update-school,set-school-status}.ts` (+ `.spec.ts`), `errors/last-active-school-error.ts`; repositórios `groups`/`schools` (editar)
- [ ] `src/domain/iam/application/useCases/{set-user-school-roles,get-user-school-roles}.ts` (+ `.spec.ts`)
- [ ] `src/domain/iam/application/useCases/{assign-role-to-user,provision-group-roles,authenticate,refresh-session,get-me,get-audit-trail,create-user-account,list-my-accessible-schools}.ts` (editar); repositórios `user-roles`/`users`/`audit-logs` (editar)
- [ ] `src/domain/iam/enterprise/entities/audit-log.ts` (+ `actorKind`) e `src/domain/iam/application/services/persistent-audit-logger.ts` (snapshot do ator, `schoolId` explícito)
- [ ] `src/domain/academic/application/useCases/{create-schedule-slot,update-schedule-slot,get-teacher-schedule}.ts` (editar), `errors/teacher-not-linked-to-school-error.ts`, `repositories/schedule-slots-repository.ts` (editar)

**API — infra**
- [ ] `prisma/schema.prisma` + migração (ordem em Persistência)
- [ ] `src/infra/database/prisma/repositories/prisma-person-school-links-repository.ts` (novo) + edições listadas
- [ ] `src/infra/database/prisma/mappers/person-school-link-mapper.ts` (novo) + teacher/staff/group
- [ ] `src/infra/database/prisma/prisma.service.ts` (comentário do `raw`)
- [ ] `src/infra/http/controllers/` — 14 controllers novos da tabela HTTP (+ `.e2e-spec.ts`); editar `get-me`, `create-schedule-slot`, `update-schedule-slot`, `register-student`, `register-teacher`, `register-staff`, `link-guardian-to-student`
- [ ] `src/infra/http/controllers/schemas.ts` (+ `paginationQuerySchema`, `cpfSchema`)
- [ ] `src/infra/http/presenters/{teacher,staff,me,audit-log}-presenter.ts` (editar)
- [ ] `src/scripts/report-invalid-documents.ts` + script `db:report-documents` no `package.json`
- [ ] `test/factories/make-valid-cpf.ts` + troca de CPFs fictícios nas specs/factories existentes
- [ ] Registro em `DatabaseModule`/`HttpModule`

**Web**
- [ ] `shared/auth/{permissions,require-access}.ts` (+ testes); `shared/ui/{AppSidebar,NavMain}.tsx` (filtro por `access`); layout do portal passa `access`
- [ ] `requireAccess` no topo de cada página interna, conforme o mapa tela → regra
- [ ] `shared/lib/documents.ts` (+ teste); schemas de cadastro/edição de pessoa com `isValidCpf`
- [ ] Páginas e componentes de "Telas desta ficha"; remover `features/people/components/StudentSearch.tsx`
- [ ] `features/academic/components/{ScheduleSlotForm,TeacherScheduleSearch}.tsx` (select de professor)
- [ ] `features/iam/audit-modules.ts` (novo); `admin/audit/page.tsx` (select de módulo); `features/iam/components/AuditLogTable.tsx` (rótulo de módulo, "Admin do grupo")

**Docs as-built** (ao concluir)
- [ ] `diceduc-api/.claude/dominios/{people,tenancy,iam,academic}.md` e `arquitetura.md` (`core/documents`, novos usos de `raw`, paginação, `PersonSchoolLink`, regra de login)
- [ ] `diceduc-web/.claude/dominios/{people,tenancy,iam,academic}.md` e `arquitetura.md` (controle de acesso por `access`, `shared/lib/documents.ts`)

## Testes

- In-memory: `in-memory-person-school-links-repository.ts` (novo); estender students/guardians/teachers/staff/schedule-slots/user-roles/users/schools/groups com os métodos novos.
- Factories: `make-person-school-link.ts`, `make-valid-cpf.ts`; `make-teacher`/`make-staff` sem `schoolId`.
- Unit:
  - Documentos: fixtures da seção Documentos (`detectDocumentType`, `isValidCpf`, `isValidCnpj`, `normalizeDocument`).
  - CPF na edição: inválido → `InvalidDocumentError`; secretaria mudando → `NotAllowedError`; secretaria reenviando o mesmo CPF com máscara → ok; `VICE_PRINCIPAL`/`PRINCIPAL`/`ADMIN` mudando → ok e gravado sem máscara; CPF de outro registro do group (mesmo com máscara diferente) → `CpfAlreadyInUseError`; CPF legado inválido não enviado não bloqueia editar nome. Para aluno, professor e funcionário.
  - Cadastros existentes rejeitam CPF inválido e gravam normalizado.
  - `UpdateStudent` removendo o último documento ou contato → `InvalidStudentDataError`.
  - Professor sem vínculo na escola da sessão (mas existente no group) → `ResourceNotFoundError` em update/status e em `GetTeacherSchedule`.
  - `SetTeacherStatus(INACTIVE)` com horário vigente → `TeacherHasActiveAssignmentsError` com ids; só com horário encerrado → ok; **papéis e `User.status` intactos** depois de inativar e de reativar.
  - Reativar sem vínculo na escola → `ResourceNotFoundError`.
  - Horários: criar/editar slot com professor sem vínculo, com vínculo `INACTIVE` ou inexistente → `TeacherNotLinkedToSchoolError`; com vínculo ativo → ok.
  - Transfer: não-`ADMIN` → `NotAllowedError`; origem = destino; escola de outro group; destino inativo; origem sem vínculo; origem `INACTIVE` → `PersonNotActiveInSchoolError`; destino já `ACTIVE` → `AlreadyLinkedToSchoolError`; horário vigente na origem; sucesso **apaga** o vínculo de origem, cria (ou reativa, se havia `INACTIVE`) o destino, move papéis sem duplicar e audita; funciona com sessão numa terceira escola.
  - `ListTeachers`/`ListStaff`: sessão de responsável/aluno (restrita por `allowedStudentIds`) → `NotAllowedError`; `scope=group` por não-`ADMIN` → `NotAllowedError`; `searchBy` name/cpf/role; filtro de status; `total` com paginação.
  - `SetUserSchoolRoles`: papel numa escola não altera o da outra; secretaria despromovendo `PRINCIPAL`/`VICE_PRINCIPAL` → `NotAllowedError`; `ADMIN` na lista → `NotAllowedError`; cria vínculo quando não existia; não reativa vínculo `INACTIVE`; lista vazia mantém vínculo.
  - `SetSchoolStatus`: última escola ativa → `LastActiveSchoolError`; não-`ADMIN` → `NotAllowedError`.
  - `GetMe`: `access` traz só papéis group-wide + da escola da sessão, com permissões mescladas.
  - `SetUserStatus` (F1-E10): desativar/reativar conta preserva `UserRole`.
  - `CreateUserAccount` para professor sem vínculo na escola da sessão → `ResourceNotFoundError`.
  - `ListMyAccessibleSchools` para professor `INACTIVE` na A e `ACTIVE` na B → só B.
  - `GetAuditTrail` por não-admin filtrando pelo `userId` de um admin → nenhum log `GROUP_ADMIN`.
  - Auditoria: `GetAuditTrail` por `ADMIN` traz logs de todas as escolas do group e os de `schoolId: null`; por `PRINCIPAL`/`SECRETARY` só os da escola da sessão (mesmo tendo papel em outra); `PersistentAuditLogger` grava `actorKind = GROUP_ADMIN` para ator `ADMIN` e respeita `schoolId` explícito/`null`; transferência gera um log em cada escola.
- E2E:
  - Isolamento: `PATCH /schools/:id` de outro group → 404; `GET /teachers` na escola A não traz professor só vinculado à B; `PATCH /teachers/:id` de professor da B a partir da A → 404; `GET /teachers?scope=group` por secretaria → 403.
  - Login: professor `INACTIVE` na A e `ACTIVE` na B não loga na A (`SchoolAccessDenied`), loga na B; `INACTIVE` em todas → não loga; reativado → loga com os mesmos papéis.
  - Escola inativada não aceita login e some do branding (regressão).
  - Transferência por `ADMIN` logado numa terceira escola; com horário vigente → 409 com `scheduleSlotIds`; depois dela não existe linha de vínculo na origem.
  - `POST /schedule-slots` com professor sem vínculo → 400.
  - `GET /audit-logs`: admin do group A nunca recebe log do group B; diretor da escola A não recebe log da escola B nem de nível de group; log feito por admin vem com `actor.kind = 'GROUP_ADMIN'` e sem `userId`; `module=xyz` → 400.
  - `POST /teachers` com CPF de DV inválido → 400; com máscara → gravado sem máscara.
  - Migração: dados pré-existentes de professor/funcionário terminam com exatamente um vínculo `ACTIVE`; CPFs com máscara ficam normalizados; colisão pós-normalização aborta.
- Web (Vitest): `permissions.ts` (`can`/`hasAnyRole` com permissões mescladas); filtro do menu esconde itens e grupos vazios; `documents.ts` com as fixtures; `TeachersTable` mostra 409 de horários com link; `TransferPersonDialog` lista origens só com vínculo ativo e tira a origem do destino; campo CPF desabilitado sem papel privilegiado; `AuditLogTable` mostra rótulo do módulo e "Admin do grupo".

## Definition of Done

- [ ] Critérios de aceite de `F1-E11-U01` a `F1-E11-U06` no BACKLOG satisfeitos, mais D1–D13 desta spec.
- [ ] Testes unitários e e2e listados acima passando; `lint`, `typecheck`, `build` limpos em `diceduc-api` e `diceduc-web`.
- [ ] Migração aplicada sem perda: todo `Teacher`/`Staff` pré-existente com um vínculo `ACTIVE`; CPFs normalizados.
- [ ] `pnpm db:provision-roles` e `pnpm db:report-documents` executados no deploy — anotado no PR.
- [ ] Nenhuma página interna sem `requireAccess`; nenhum item de menu visível sem a regra correspondente.
- [ ] Docs as-built atualizados nos dois repos.
- [ ] `.claude/docs/features/README.md`: F1-E11 para 🟢 após implementado.
