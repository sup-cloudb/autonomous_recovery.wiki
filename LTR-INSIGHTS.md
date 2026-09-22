# Long-Term Retention (LTR) no Autonomous Recovery Service

## O que é LTR

**Long-Term Retention (LTR)** é um ponto de recuperação de longa duração criado sob demanda para um banco protegido pelo Oracle Database Autonomous Recovery Service (ARS).

Ele serve para retenção regulatória, auditoria, fechamento mensal/anual ou uma cópia de referência antes de uma mudança importante.

![LTR criado pela OCI Console](assets/01-ltr-console.png)

<img width="1252" height="565" alt="image" src="https://github.com/user-attachments/assets/ca9495a1-4a48-4c9f-a416-2cfb1b275e5e" />


## Em uma frase

> O LTR preserva um ponto específico do banco por um prazo próprio, sem estender nem interromper a janela operacional de backups incrementais.

---

## Arquitetura observada

```mermaid
flowchart TB
    DB["Banco protegido"] -->|"incrementais e redo"| ARS["Autonomous Recovery Service"]
    CONSOLE["OCI Console: Create LTR"] --> ARS
    ARS --> CAT["Catálogo DBRS\nTag LTR + KEEP"]
    ARS --> STORE["Object Storage\ntenancy Oracle-managed"]
```

O banco continua enviando backups incrementais para o ARS. Quando um LTR é solicitado, o ARS cria uma cópia de arquivamento a partir dos dados de proteção **disponíveis no Recovery Appliance** e a mantém até a data de expiração definida. OU SEJA, ELE NAO FAZ UM NOVO BACKUP FULL NO BANCO DE ORIGEM, ELE NAO EMITE UM NOVO COMANDO BACKUP DATABASE LEVEL 0 e sim, faz a copia e indexacao por dentro do ARS.

### O LTR quebra o incremental-forever?

Não. A policy curta continua enviando incrementais e redo normalmente. O LTR é uma cópia de arquivamento separada, criada no lado do Recovery Appliance.

---
## Como o LTR aparece no RMAN

O LTR não é iniciado por um comando `RMAN> BACKUP ...` executado no banco de origem. Ele é solicitado pela Console/API do OCI e criado pelo ARS.


[opc@hostvmy1-wlnlf ~]$ sudo su - oracle
Last login: Tue Sep 22 10:42:53 -03 2026 on pts/1
[oracle@hostvmy1-wlnlf ~]$ . DB26AI.env
[oracle@hostvmy1-wlnlf ~]$ rman target  /

Recovery Manager: Release 23.26.1.0.0 - Production on Tue Sep 22 10:43:18 2026
Version 23.26.1.0.0

Copyright (c) 1982, 2026, Oracle and/or its affiliates.  All rights reserved.

connected to target database: DB26AI (DBID=4146941561)

RMAN> list backup of database ;
list backup of database ;
using target database control file instead of recovery catalog

List of Backup Sets
===================

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
67      Incr 0  72.25M     SBT_TAPE    00:00:01     21-SEP-26
        BP Key: 67   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L01790021705784TVS
        Handle: 2shi57l1_92_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 67
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  7    0  Incr 44806647   21-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/DATAFILE/USERS.OMF.19F5CBB8

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
68      Incr 0  1.75M      SBT_TAPE    00:00:01     21-SEP-26
        BP Key: 68   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L01790021705784TVS
        Handle: 2tii57l2_93_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 68
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  5    0  Incr 44806651   21-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/DATAFILE/UNDOTBS1.OMF.19D8BA9F

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
69      Incr 0  1.19G      SBT_TAPE    00:00:10     21-SEP-26
        BP Key: 69   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L01790021705784TVS
        Handle: 2uji57l3_94_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 69
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    0  Incr 44806655   21-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/DATAFILE/SYSTEM.OMF.7EDB07E0

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
70      Incr 0  6.53G      SBT_TAPE    00:00:33     21-SEP-26
        BP Key: 70   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L01790021705784TVS
        Handle: 2rhi57l1_91_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 70
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  3    0  Incr 44806643   21-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/DATAFILE/SYSAUX.OMF.422C06ED

  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  2    0  Incr 32529618   27-AUG-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/40B664CF931B20C0E0635907F40A6505/DATAFILE/SYSTEM.OMF.727E8080

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
91      Incr 0  379.00M    SBT_TAPE    00:00:01     21-SEP-26
        BP Key: 91   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L01790021705784TVS
        Handle: 3jpl57o9_115_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 91
  Container ID: 2, PDB Name: PDB$SEED
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  4    0  Incr 32529618   27-AUG-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/40B664CF931B20C0E0635907F40A6505/DATAFILE/SYSAUX.OMF.7EAA965A


...


BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
142     Incr 1  256.00K    SBT_TAPE    00:00:01     22-SEP-26
        BP Key: 142   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L11790064221040DEP
        Handle: 57jvdg23_167_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 142
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  7    1  Incr 45174405   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/DATAFILE/USERS.OMF.19F5CBB8

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
143     Incr 1  114.00M    SBT_TAPE    00:00:01     22-SEP-26
        BP Key: 143   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L11790064221040DEP
        Handle: 56jvdg23_166_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 143
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  3    1  Incr 45174401   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/DATAFILE/SYSAUX.OMF.422C06ED

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
144     Incr 1  28.75M     SBT_TAPE    00:00:01     22-SEP-26
        BP Key: 144   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L11790064221040DEP
        Handle: 58kvdg24_168_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 144
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  5    1  Incr 45174409   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/DATAFILE/UNDOTBS1.OMF.19D8BA9F

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
145     Incr 1  22.75M     SBT_TAPE    00:00:00     22-SEP-26
        BP Key: 145   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L11790064221040DEP
        Handle: 59mvdg26_169_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 145
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    1  Incr 45174413   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/DATAFILE/SYSTEM.OMF.7EDB07E0

...

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
163     Incr 1  256.00K    SBT_TAPE    00:00:00     22-SEP-26
        BP Key: 163   Status: AVAILABLE  Compressed: NO  Tag: DBTREGULAR-L11790064221040DEP
        Handle: 5r30eg2j_187_1_1   Media: Recovery Appliance (DB26AI)
  List of Datafiles in backup set 163
  Container ID: 5, PDB Name: PDBCLONE10
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  39   1  Incr 45174491   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/459D874744CA2628E0632F00020AF296/DATAFILE/USERS.OMF.2BA4122E


RMAN>


Mesmo assim, no catálogo DBRS ele aparece como um backup RMAN:

```text
Device Type: SBT_TAPE
Tag: LTR_...
Handle: RA_SBT_...
Keep: BACKUP_LOGS
Until: <data de expiração>
```

O atributo `KEEP` tem efeito semelhante a um backup RMAN arquivístico com `KEEP UNTIL TIME`: o LTR fica protegido até a data indicada, juntamente com os logs necessários para recuperação.

### Onde consultar

Use o catálogo do Recovery Appliance:

```bash
rman target / catalog /@DBRS
```

```rman
LIST BACKUP TAG 'LTR_<identificador>';
LIST BACKUPPIECE TAG 'LTR_<identificador>';
```

No ambiente validado, o LTR não apareceu ao usar apenas `rman target /`, pois o control file local não recebe todos os metadados de artefatos criados internamente pelo appliance.

---

## Por que o LTR não aparece no bucket da tenancy

O ARS usa infraestrutura em uma tenancy gerenciada pela Oracle. As peças do LTR não são objetos no bucket do cliente e não podem ser administradas pela página de Object Storage da tenancy.

Isso cria um **air gap lógico**:

- permissões sobre buckets da tenancy do cliente não dão acesso às peças brutas do LTR;
- o banco troca dados de backup/restore com o ARS por endpoint privado;
- o LTR é administrado pela OCI Console/API do Recovery Service;
- IAM do Recovery Service ainda determina quem pode criar, alterar ou solicitar exclusão do LTR.

Para retenção imutável, aplique as opções de retenção/retention lock adequadas à política de proteção.

---

## Checklist de auditoria

| Pergunta | Como validar |
|---|---|
| O LTR foi concluído? | Console: estado `Active` |
| Qual é a data de expiração? | Console ou campo `Until` no catálogo DBRS |
| As peças estão disponíveis? | `LIST BACKUPPIECE TAG 'LTR_...'` → `AVAILABLE` |
| O LTR tem retenção protegida? | Saída com `Keep: BACKUP_LOGS` |
| O banco continua protegido pela policy curta? | Conferir backups incrementais recentes na Console/DBRS |
| O LTR está em bucket próprio? | Não; validar o destino ARS e o `Media` no catálogo |

---

## Operações recomendadas

- Crie LTRs para marcos que exigem recuperação independente da janela curta.
- Use nomes claros e uma convenção de retenção, por exemplo `FECHAMENTO_2026`, `PRE_UPGRADE_26AI` ou `ANUAL_2026`.
- Audite o LTR pela Console e pelo catálogo DBRS após a criação.
- Use a Console/API do ARS para alterar retenção ou remover LTRs; não trate as peças como backups RMAN comuns para exclusão manual.
- Faça testes periódicos de criação de banco a partir de LTRs para validar o procedimento de recuperação.

---

## Página relacionada

[ARS LTR: validação rápida](Autonomous-Recovery-Service-LTR-Findings.md) contém as telas e os comandos de verificação passo a passo.

## Referências Oracle

- [Create Long-Term Retention Backups with Recovery Service](https://docs.oracle.com/en-us/iaas/recovery-service/doc/longtermbackup-LTR-recoveryservice.html)
- [Security and Availability of Recovery Service](https://docs.oracle.com/en-us/iaas/recovery-service/doc/recovery-service-backup-encryption.html)
- [Recovery Appliance Metadata Database](https://docs.oracle.com/en/engineered-systems/zero-data-loss-recovery-appliance/23.1/amagd/recovery-appliance-metadata-database1.html)
- [About Recovery Appliance Incremental-Forever Backup Strategy](https://docs.oracle.com/en/engineered-systems/zero-data-loss-recovery-appliance/23.1/ampdb/recovery-appliance-incremental-forever-backup-strategy.html)
