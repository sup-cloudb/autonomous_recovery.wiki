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

```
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


RMAN>
```
Ou seja, nao aparece o LTR com uma visao direto do controlfile.

Porem no catálogo DBRS ele aparece como um backup RMAN:

```
[oracle@hostvmy1-wlnlf ~]$ export TNS_ADMIN=/var/opt/oracle/dbaas_acfs/DB26AI/TEMP_TNS
[oracle@hostvmy1-wlnlf ~]$  rman target  / CATALOG "/@DBRS"

Recovery Manager: Release 23.26.1.0.0 - Production on Tue Sep 22 10:51:31 2026
Version 23.26.1.0.0

Copyright (c) 1982, 2026, Oracle and/or its affiliates.  All rights reserved.

connected to target database: DB26AI (DBID=4146941561)
connected to recovery catalog database
PL/SQL package ZRCVPZWGLPWEEWQGOWQLBTJIJC.DBMS_RCVCAT version 23.04.00.23. in RCVCAT database is not current version 23.26.01.00
PL/SQL package ZRCVPZWGLPWEEWQGOWQLBTJIJC.DBMS_RCVMAN version 23.04.00.23 in RCVCAT database is not current version 23.26.01.00


RMAN> list backup of database summary ;
list backup of database summary ;

List of Backups
===============
Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
142365666 B  0  A SBT_TAPE    21-SEP-26       1       2       YES        DBTREGULAR-L01790021705784TVS
142365679 B  0  A SBT_TAPE    21-SEP-26       1       2       YES        DBTREGULAR-L01790021705784TVS
142584579 B  1  A SBT_TAPE    22-SEP-26       1       2       YES        DBTREGULAR-L11790064221040DEP
142584583 B  0  A SBT_TAPE    22-SEP-26       1       2       YES        DBTREGULAR-L11790064221040DEP
142584587 B  1  A SBT_TAPE    22-SEP-26       1       2       YES        DBTREGULAR-L11790064221040DEP
142584592 B  1  A SBT_TAPE    22-SEP-26       1       2       YES        DBTREGULAR-L11790064221040DEP
142584599 B  0  A SBT_TAPE    22-SEP-26       1       2       YES        DBTREGULAR-L11790064221040DEP
142586372 B  0  A SBT_TAPE    22-SEP-26       1       2       YES        DBTREGULAR-L11790064221040DEP
142654693 B  0  A SBT_TAPE    22-SEP-26       1       1       YES        LTR_20260922104900401_238062
142654701 B  0  A SBT_TAPE    22-SEP-26       1       1       YES        LTR_20260922104900401_238062
142654986 B  0  A SBT_TAPE    22-SEP-26       1       1       YES        LTR_20260922104900401_238062
142655012 B  0  A SBT_TAPE    22-SEP-26       1       1       YES        LTR_20260922104900401_238062
142655025 B  0  A SBT_TAPE    22-SEP-26       1       1       YES        LTR_20260922104900401_238062
142655037 B  0  A SBT_TAPE    22-SEP-26       1       1       YES        LTR_20260922104900401_238062
142655058 B  0  A SBT_TAPE    22-SEP-26       1       1       YES        LTR_20260922104900401_238062


RMAN> list backup of database ;

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
142654851 Incr 0  256.00K    SBT_TAPE    05:57:35     22-SEP-26
        BP Key: 142654852   Status: AVAILABLE  Compressed: YES  Tag: LTR_20260922104900401_238062
        Handle: RA_SBT_DB26AI_142654682_a252ug2d_660474178_1_3_142584793_1573304491_196697   Media: idy9y91dv9oy.objectstora~.ca-m~/YUL-002-cl-196697-DB26AI_PPB_YUL
        `Keep: BACKUP_LOGS`        Until: 20-JAN-27
  List of Datafiles in backup set 142654851
  Container ID: 4, PDB Name: PDBNOVO2
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  47   0  Incr 45174453   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/459D5AF359150EABE0632F00020A598B/DATAFILE/UNDO_6.OMF.53C6AD41

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
142654913 Incr 0  281.50M    SBT_TAPE    05:57:42     22-SEP-26
        BP Key: 142654914   Status: AVAILABLE  Compressed: YES  Tag: LTR_20260922104900401_238062
        Handle: RA_SBT_DB26AI_142654682_ok52ug2e_660284180_1_3_142584839_1573304491_196697   Media: idy9y91dv9oy.objectstora~.ca-m~/YUL-002-cl-196697-DB26AI_PPB_YUL
        **Keep: BACKUP_LOGS**        Until: 20-JAN-27
  List of Datafiles in backup set 142654913
  Container ID: 4, PDB Name: PDBNOVO2
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  28   0  Incr 45174461   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/459D5AF359150EABE0632F00020A598B/DATAFILE/SYSTEM.OMF.28BE8CB4

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
142654917 Incr 0  748.75M    SBT_TAPE    05:57:48     22-SEP-26
        BP Key: 142654918   Status: AVAILABLE  Compressed: YES  Tag: LTR_20260922104900401_238062
        Handle: RA_SBT_DB26AI_142654682_h052ug2a_660294176_1_3_142584819_1573304491_196697   Media: idy9y91dv9oy.objectstora~.ca-m~/YUL-002-cl-196697-DB26AI_PPB_YUL
        Keep: BACKUP_LOGS        Until: 20-JAN-27
  List of Datafiles in backup set 142654917
  Container ID: 4, PDB Name: PDBNOVO2
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  29   0  Incr 45174443   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/459D5AF359150EABE0632F00020A598B/DATAFILE/SYSAUX.OMF.5666D498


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

exemplo : 
> bucket com namespace do tenancy user
<img width="775" height="478" alt="image" src="https://github.com/user-attachments/assets/e59f1136-6188-4876-a0f6-dbe7b183349c" />

e o backup esta em outro namespace : 

```
BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
142655037 Incr 0  743.25M    SBT_TAPE    05:58:01     22-SEP-26
        BP Key: 142655038   Status: AVAILABLE  Compressed: YES  Tag: LTR_20260922104900401_238062
        Handle: RA_SBT_DB26AI_142654682_l652ug2f_660374182_1_3_142585528_1573304491_196697   Media: **idy9y91dv9oy**.objectstora~.ca-m~/YUL-002-cl-196697-DB26AI_PPB_YUL
        Keep: BACKUP_LOGS        Until: 20-JAN-27
  List of Datafiles in backup set 142655037
  Container ID: 5, PDB Name: PDBCLONE10
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  37   0  Incr 45174470   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/459D874744CA2628E0632F00020AF296/DATAFILE/SYSAUX.OMF.203EF133

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
142655058 Incr 0  281.50M    SBT_TAPE    05:58:02     22-SEP-26
        BP Key: 142655059   Status: AVAILABLE  Compressed: YES  Tag: LTR_20260922104900401_238062
        Handle: RA_SBT_DB26AI_142654682_sq52ug2i_660364186_1_3_142586372_1573304491_196697   Media: **idy9y91dv9oy**.objectstora~.ca-m~/YUL-002-cl-196697-DB26AI_PPB_YUL
        Keep: BACKUP_LOGS        Until: 20-JAN-27
  List of Datafiles in backup set 142655058
  Container ID: 5, PDB Name: PDBCLONE10
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  36   0  Incr 45174486   22-SEP-26              NO    @QNcL8Ar9/VMCND2-95CA858275ACEFCBFF6299BA9E8C2A85/DB26AI_PPB_YUL/459D874744CA2628E0632F00020AF296/DATAFILE/SYSTEM.OMF.558985A3
```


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
