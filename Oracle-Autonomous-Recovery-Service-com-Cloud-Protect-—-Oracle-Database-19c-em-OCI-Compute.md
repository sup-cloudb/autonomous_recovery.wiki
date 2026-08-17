# Oracle Autonomous Recovery Service com Cloud Protect — Oracle Database 19c em OCI Compute

## Objetivo

Este documento descreve, passo a passo, o laboratório realizado para proteger um Oracle Database 19c instalado manualmente em uma OCI Compute Instance utilizando:

* Oracle Autonomous Recovery Service
* Cloud Protect Fleet Agent
* SQLcl `rcv`
* RMAN
* TDE Wallet
* Real-Time Redo

O objetivo principal do teste foi responder à seguinte pergunta:

> É possível proteger com o Autonomous Recovery Service, via Cloud Protect, um Oracle Database cujos datafiles não estão criptografados com TDE?

O resultado do laboratório foi **sim**.

A database permaneceu com seus tablespaces/datafiles não criptografados, enquanto:

* TDE Wallet foi configurada;
* TDE master encryption keys foram criadas;
* Wallet foi configurada como AUTOLOGIN;
* Cloud Protect passou no `Encryption Key Check`;
* Database foi registrada como Protected Database;
* Backup Level 0 foi enviado com sucesso;
* Real-Time Redo foi habilitado.

> **Importante:** este documento registra um resultado prático de laboratório. Ele não deve ser interpretado como uma declaração oficial da matriz de suporte Oracle para Oracle Database self-managed em OCI Compute.

---

# 1. Ambiente utilizado

## Oracle Database

```text
Oracle Database 19c Enterprise Edition
Release: 19.0.0.0.0
RU: 19.29.0.0.0
```

Database:

```text
DB_UNIQUE_NAME = ORCL
```

PDB:

```text
ORCLPDB
```

## Sistema operacional

```text
Oracle Linux Server 8.10
x86-64
```

## SQLcl

Versão utilizada:

```text
SQLcl: Release 26.2.1
```

## Região OCI

```text
Canada Southeast (Montreal)
ca-montreal-1
```

---

# 2. Estado inicial da database

Inicialmente nenhum tablespace estava criptografado.

Consulta:

```sql
SELECT con_id,
       tablespace_name,
       encrypted
FROM cdb_tablespaces
ORDER BY con_id, tablespace_name;
```

Resultado esperado:

```text
SYSTEM      NO
SYSAUX      NO
TEMP        NO
UNDOTBS1    NO
USERS       NO
```

Isso foi mantido durante todo o laboratório.

---

# 3. Verificação inicial da TDE Wallet

Consulta:

```sql
SELECT con_id,
       status,
       wallet_type,
       wrl_type,
       wrl_parameter
FROM v$encryption_wallet
ORDER BY con_id;
```

Inicialmente o estado era:

```text
STATUS          WALLET_TYPE
--------------- -----------
NOT_AVAILABLE   UNKNOWN
```

O Oracle estava procurando a wallet em:

```text
/u01/app/oracle/admin/ORCL/wallet
```

---

# 4. Configuração da TDE Wallet

Foi utilizado:

```text
WALLET_ROOT=/u01/app/oracle/admin/ORCL/wallet
```

e:

```text
TDE_CONFIGURATION=KEYSTORE_CONFIGURATION=FILE
```

O keystore efetivo ficou em:

```text
/u01/app/oracle/admin/ORCL/wallet/tde
```

Arquivos observados:

```text
ewallet.p12
ewallet_2026081718424919_recovery_service_test.p12
```

---

# 5. Criação das TDE Master Keys

Após criação e abertura do keystore, foram criadas as master encryption keys.

Posteriormente elas puderam ser confirmadas com:

```sql
SELECT con_id,
       key_id,
       creation_time,
       activation_time,
       tag,
       keystore_type
FROM v$encryption_keys
ORDER BY con_id, creation_time;
```

Foram encontradas chaves para:

```text
CON_ID 1
CON_ID 3
```

As chaves foram criadas antes do onboarding e antes do primeiro backup do Recovery Service.

Isso é importante porque posteriormente foi possível confirmar que o Cloud Protect **não criou novas TDE master keys durante o backup**.

---

# 6. Configuração de AUTOLOGIN

Foi criado o auto-login keystore:

```sql
ADMINISTER KEY MANAGEMENT
CREATE AUTO_LOGIN KEYSTORE
FROM KEYSTORE '/u01/app/oracle/admin/ORCL/wallet/tde'
IDENTIFIED BY "<WALLET_PASSWORD>";
```

Isso criou:

```text
cwallet.sso
```

Foi realizado restart da database para validar que a wallet abriria automaticamente:

```sql
shutdown abort;
startup;
```

Depois:

```sql
SELECT con_id,
       status,
       wallet_type
FROM v$encryption_wallet
ORDER BY con_id;
```

Resultado:

```text
CON_ID STATUS WALLET_TYPE
------ ------ -----------
1      OPEN   AUTOLOGIN
2      OPEN   AUTOLOGIN
3      OPEN   AUTOLOGIN
```

Com isso foi comprovado que a wallet estava disponível automaticamente após restart.

---

# 7. Verificação da biblioteca `libra.so`

No Oracle Database 19.29 a biblioteca necessária já estava presente:

```bash
ls -l $ORACLE_HOME/lib/libra.so
```

Resultado:

```text
/u01/app/oracle/product/19c/dbhome_1/lib/libra.so
```

---

# 8. Atualização do SQLcl

A versão antiga:

```text
SQLcl 21.4
```

não reconhecia:

```text
rcv
```

Após atualização:

```bash
sql -version
```

Resultado:

```text
SQLcl: Release 26.2.1
```

O comando `rcv` passou a estar disponível.

---

# 9. Configuração da autenticação OCI

Foi criada uma API Signing Key pela OCI Console.

Estrutura utilizada:

```text
/home/oracle/.oci/
├── config
└── oci_api_key.pem
```

Permissões:

```bash
chmod 700 /home/oracle/.oci
chmod 600 /home/oracle/.oci/config
chmod 600 /home/oracle/.oci/oci_api_key.pem
```

Exemplo do arquivo:

```ini
[DEFAULT]
user=<USER_OCID>
fingerprint=<FINGERPRINT>
tenancy=<TENANCY_OCID>
region=ca-montreal-1
key_file=/home/oracle/.oci/oci_api_key.pem
```

> Não publicar private keys, fingerprints ou OCIDs reais em repositórios públicos.

## Erro encontrado

Inicialmente havia um comentário na mesma linha de `key_file`:

```text
# TODO
```

Isso provocou:

```text
RCV-00230: Failed to update permissions for file ...
```

A linha correta ficou:

```ini
key_file=/home/oracle/.oci/oci_api_key.pem
```

Depois:

```text
rcv configure authentication -method api_key -oci_config /home/oracle/.oci/config
```

Resultado:

```text
rcv configure authentication completed successfully
```

Validação:

```text
rcv show authentication
```

Resultado:

```text
OCI API Authentication Method: API_KEY
OCI Config File: /home/oracle/.oci/config
Profile Name: DEFAULT
```

---

# 10. Atenção à região OCI

Inicialmente o arquivo estava configurado incorretamente com:

```ini
region=us-ashburn-1
```

Enquanto todos os recursos estavam em:

```text
ca-montreal-1
```

Foi corrigido para:

```ini
region=ca-montreal-1
```

Depois a autenticação foi reconfigurada:

```text
rcv configure authentication -method api_key -oci_config /home/oracle/.oci/config
```

---

# 11. Recovery Service Subnet

Foi utilizada uma Recovery Service Subnet já existente.

Exemplo:

```text
Name: recovery_sub
State: Active
Region: ca-montreal-1
```

Validação pelo Cloud Protect:

```text
rcv show recovery_service_subnet -id <RECOVERY_SERVICE_SUBNET_OCID>
```

Resultado:

```text
Lifecycle State: Active
```

---

# 12. Protection Policy

Foi utilizada a policy Oracle-defined:

```text
Bronze
```

Retenção:

```text
14 days
```

Validação:

```text
rcv show protection_policy -id <BRONZE_POLICY_OCID>
```

Resultado:

```text
Display Name: Bronze
Lifecycle State: Active
Backup Retention Period: 14 days
```

---

# 13. Criação do usuário SYSBACKUP do Cloud Protect

No SQLcl:

```text
rcv add sysbackup_user -db_unique_name ORCL -oracle_home /u01/app/oracle/product/19c/dbhome_1 -oracle_sid ORCL
```

Resultado:

```text
rcv add sysbackup_user completed successfully
```

O Fleet Agent informou que a database poderia ser acessada usando:

```bash
sql -name orcl_rcv_conn
```

> O alias foi criado em minúsculas.

---

# 14. Pré-checks de onboarding

Conectado via:

```bash
sql -name orcl_rcv_conn
```

foi executado:

```text
rcv run checks -group ONBOARDING_PRECHECKS
```

Inicialmente houve falha:

```text
Archive Log Mode Check
Status: FAIL
```

Motivo:

```text
Database is not configured to archive redo logs.
```

---

# 15. Ativação de ARCHIVELOG

Como SYSDBA:

```sql
shutdown immediate;
startup mount;
alter database archivelog;
alter database open;
```

Validação:

```sql
archive log list;
```

Depois os prechecks passaram:

```text
Archive Log Mode Check       PASS
Backup Tape IO Slaves Check  PASS
Database Status Check        PASS
Database Version Check       PASS
Encryption Key Check         PASS
```

O ponto importante para este laboratório foi:

```text
Encryption Key Check: PASS
```

apesar dos datafiles permanecerem:

```text
ENCRYPTED = NO
```

---

# 16. Validação do onboarding

Antes do registro real foi utilizado `-validate`:

```text
rcv add database \
-compartment_id <COMPARTMENT_OCID> \
-recovery_service_subnets <RECOVERY_SERVICE_SUBNET_OCID> \
-protection_policy_id <BRONZE_POLICY_OCID> \
-validate
```

No SQLcl o comando foi executado em uma linha.

---

# 17. Problema com `compartment_id`

O `-validate` inicialmente falhou com:

```text
CreateProtectedDatabase
404 NotAuthorizedOrNotFound
```

Foram investigados:

* IAM;
* região;
* Recovery Service Subnet;
* Protection Policy;
* policies do serviço `rcs`;
* endpoint;
* payload da API.

O TRACE mostrou:

```text
Request Endpoint:
https://recovery.ca-montreal-1.oci.oraclecloud.com/20210216/protectedDatabases
```

e:

```text
opcDryRun=true
```

A causa real foi finalmente identificada:

> **O OCID do compartment utilizado estava incorreto.**

Depois de corrigir o `compartment_id`, o comando:

```text
rcv add database ... -validate
```

retornou:

```text
Database is ready to be onboarded to Recovery Service.
rcv add database completed successfully
```

---

# 18. Registro da database

Depois da validação foi executado o mesmo comando sem:

```text
-validate
```

Exemplo:

```text
rcv add database \
-compartment_id <CORRECT_COMPARTMENT_OCID> \
-recovery_service_subnets <RECOVERY_SERVICE_SUBNET_OCID> \
-protection_policy_id <BRONZE_POLICY_OCID>
```

O onboarding passou por nove etapas:

```text
1. Prechecks
2. Initializing metadata directory
3. Onboarding database to Recovery Service
4. Updating client configuration
5. Registering database with recovery catalog
6. Configuring RMAN
7. Backing up control file
8. Saving metadata
9. Scheduling tasks
```

Resultado:

```text
rcv add database completed successfully
```

---

# 19. Validação do Protected Database

Foi executado:

```text
rcv show database
```

Resultado:

```text
DB Unique Name:    orcl
Display Name:      orcl
Status:            Active
Protection Policy: Bronze
Retention Period:  14 days
Real-time Redo:    false
```

A database passou então a aparecer na OCI Console em:

```text
Oracle AI Database
→ Database Backups
→ Protected Databases
```

---

# 20. Primeiro backup

Foi executado um backup Level 0:

```text
rcv backup database -level 0
```

Resultado:

```text
rcv backup database completed successfully
```

---

# 21. Backup registrado no RMAN

No RMAN:

```rman
LIST BACKUP OF DATABASE;
```

As peças apareceram com:

```text
Device Type: SBT_TAPE
Media: Recovery Appliance (ORCL)
```

Exemplo:

```text
Tag: CE_L0_DB_BP_...
Handle: CE_..._ORCL_...
Media: Recovery Appliance (ORCL)
```

---

# 22. Configuração RMAN tradicional

No RMAN:

```rman
show all;
```

Resultado relevante:

```text
CONFIGURE ENCRYPTION FOR DATABASE ON;
CONFIGURE ENCRYPTION ALGORITHM 'AES128';
```

---

# 23. Configuração RMAN do Cloud Protect

No SQLcl:

```text
rcv show rman
```

Resultado:

```text
compression_algorithm           LOW
archive_log_backup_interval     3600
client_max_channels             16
lib_ra_location                 /u01/app/oracle/product/19c/dbhome_1/lib/libra.so
encryption_algorithm            AES256
preferred_backup_db_unique_name ORCL
rman_version                    19.29.0.0.0
```

Isso mostra que o Fleet Agent mantém configurações próprias para o fluxo do Recovery Service.

---

# 24. Investigação da criptografia das backup pieces

Consulta:

```sql
SELECT recid,
       device_type,
       encrypted,
       tag,
       completion_time,
       handle
FROM v$backup_piece
WHERE completion_time > sysdate - 1
ORDER BY completion_time DESC;
```

Resultado observado:

```text
Archive log pieces    ENCRYPTED = YES
Controlfile pieces    ENCRYPTED = YES
Datafile Level 0      ENCRYPTED = NO
```

Exemplos:

```text
CE_ARCH_BP_*       YES
TAG...             YES
CE_L0_DB_BP_*      NO
```

Uma consulta correlacionando sets e pieces confirmou:

```sql
SELECT s.recid AS bs_recid,
       p.recid AS bp_recid,
       s.backup_type,
       s.incremental_level,
       p.encrypted,
       p.tag,
       p.handle
FROM v$backup_set s
JOIN v$backup_piece p
  ON p.set_stamp = s.set_stamp
 AND p.set_count = s.set_count
ORDER BY p.recid;
```

Os Level 0 de datafiles foram:

```text
BACKUP_TYPE = I
INCREMENTAL_LEVEL = 0
ENCRYPTED = NO
```

Enquanto archive logs e controlfiles apareceram como:

```text
ENCRYPTED = YES
```

## Observação

Esse comportamento requer análise específica da arquitetura Recovery Appliance / Recovery Service e não deve ser interpretado simplesmente como prova de armazenamento em plaintext.

O laboratório demonstrou que:

* o Recovery Service aceitou o backup;
* o Cloud Protect configurou `encryption_algorithm=AES256`;
* a TDE Wallet e Encryption Key foram pré-requisitos válidos;
* archive logs e controlfiles aparecem criptografados no metadata RMAN;
* Level 0 de datafiles utilizou comportamento diferente.

---

# 25. As TDE master keys não foram recriadas durante o backup

Foi validado:

```sql
SELECT con_id,
       key_id,
       creation_time,
       activation_time,
       tag,
       keystore_type
FROM v$encryption_keys
ORDER BY con_id, creation_time;
```

As chaves existentes tinham horário anterior ao onboarding/backup.

Portanto:

> O Cloud Protect não criou uma nova TDE master key durante cada backup.

---

# 26. Wallet utilizada pelo Fleet Agent

Inicialmente o Cloud Protect utilizava:

```text
/u01/app/oracle/rcv/dbs/orcl/wallet
```

com:

```text
cwallet.sso
```

Essa wallet é utilizada pelo Fleet Agent para credenciais do Recovery Service e não deve ser confundida com a TDE wallet da database.

TDE wallet:

```text
/u01/app/oracle/admin/ORCL/wallet/tde
```

---

# 27. Habilitação do Real-Time Redo

Foi executado:

```text
rcv add realtime_redo
```

Os prechecks mostraram:

```text
ASM Wallet Check          SKIPPED
Redo Transport User       PASS
Server Seps Wallet Check  SKIPPED inicialmente
Wallet Root Setup         PASS
```

O Fleet Agent então executou:

```text
Configuring wallet and tnsnames
Verifying connection to recovery service
Configuring log archive destinations
Configuring redo transport user
Enabling real-time redo on remote nodes
Notifying control plane
```

Ao final:

```text
Action Required:
Please restart the database to finish enabling real-time redo
```

---

# 28. Restart após Real-Time Redo

Foi realizado:

```sql
shutdown immediate;
startup;
```

Depois:

```text
rcv show database
```

Resultado:

```text
Real-time Redo: true
```

---

# 29. Real-Time Redo prechecks

Executado:

```text
rcv run checks -group REALTIME_REDO_PRECHECKS
```

Resultado:

```text
ASM Wallet Check          SKIPPED
Redo Transport User       PASS
Server Seps Wallet Check  PASS
Wallet Root Setup         PASS

All checks passed.
```

O `Server Seps Wallet Check` passou depois que o Fleet Agent criou/configurou:

```text
/u01/app/oracle/admin/ORCL/wallet/server_seps
```

---

# 30. Schedules criados pelo Cloud Protect

Consulta:

```text
rcv show schedule
```

## Backup scheduler

```text
Name:    orcl_rcv_backup
Cron:    0 8/15 * * * ?
Payload: RCV FETCH TASK -SCHEDULED
```

Próxima execução observada:

```text
22:08 GMT
```

O scheduler roda aproximadamente a cada 15 minutos para buscar tarefas do control plane.

Isso **não significa que um backup Level 0/1 ocorre necessariamente a cada 15 minutos**.

---

## Rotação de credenciais VPC

```text
Name:    orcl_rcv_rotate_vpc_creds
Cron:    0 0 0 2/3 * ?
Payload: RCV CONFIGURE DATABASE -PASSWORD -SCHEDULED
```

---

## Limpeza de logs

```text
Name:    orcl_rcv_remove_logs
Cron:    0 0 0 1/1 * ?
Payload: RCV REMOVE LOG
```

Execução diária.

---

# 31. Intervalo de backup de archive logs

Consulta:

```text
rcv show rman
```

Resultado:

```text
archive_log_backup_interval = 3600
```

Ou seja:

```text
3600 segundos = 60 minutos
```

O ambiente ficou portanto com:

```text
Archived Log Backup Interval = 60 minutos
```

---

# 32. Real-Time Redo vs Archive Log Backup

Com Real-Time Redo habilitado:

```text
Real-time Redo: true
```

a arquitetura ficou:

```text
Oracle Database ORCL
        |
        +---- redo em tempo real -----> Recovery Service
        |
        +---- archived logs
                    |
                    +---- backup periódico
                          a cada 3600 segundos
                          = 60 minutos
```

O Real-Time Redo reduz a dependência do intervalo periódico de archived log backups para proteção contra perda de dados.

---

# 33. Health do Protected Database

Logo após onboarding, backup e habilitação de Real-Time Redo foi observado:

```text
Status: Active
Health: Warning
```

com:

```text
Database is not protected for 1023.0 seconds
```

e:

```text
Unprotected Window: 1023.0 seconds
```

Esse valor deve ser acompanhado com:

```text
rcv show database
```

e:

```text
rcv show restore_range
```

à medida que o Recovery Service processa redo e backups.

---

# 34. Resultado final do laboratório

Ao final:

```text
Oracle Database        19.29
OS                     Oracle Linux 8.10
Cloud Protect          SQLcl 26.2
Database               ORCL
Protected Database     Active
Protection Policy      Bronze
Retention              14 days
Recovery Service       ca-montreal-1
TDE Wallet             OPEN / AUTOLOGIN
Encryption Key Check   PASS
Datafiles encrypted    NO
Archive Log Mode       YES
Level 0 Backup         SUCCESS
Real-Time Redo         true
Archive Log interval   3600 seconds
```

---

# 35. Conclusão principal

O laboratório comprovou que foi possível registrar e proteger uma Oracle Database 19.29 instalada manualmente em uma OCI Compute Instance utilizando Cloud Protect Fleet Agent.

A database permaneceu com:

```text
datafiles/tablespaces ENCRYPTED = NO
```

mas possuía:

```text
TDE Wallet OPEN/AUTOLOGIN
TDE Master Encryption Keys
```

O Cloud Protect retornou:

```text
Encryption Key Check = PASS
```

e conseguiu:

```text
Create Protected Database
Configure RMAN
Register Recovery Catalog
Perform Level 0 Backup
Enable Real-Time Redo
```

Portanto, neste laboratório, **não foi necessário criptografar previamente todos os datafiles para que o Cloud Protect realizasse a proteção da database no Autonomous Recovery Service**.

---

# 36. Principais problemas encontrados

## SQLcl antigo

Sintoma:

```text
rcv
Unknown Command
```

Solução:

Atualizar SQLcl para versão com Cloud Protect Fleet Agent.

---

## Comentário na linha `key_file`

Sintoma:

```text
RCV-00230
Failed to update permissions for file ...
```

Causa:

```ini
key_file=/home/oracle/.oci/oci_api_key.pem # TODO
```

Correção:

```ini
key_file=/home/oracle/.oci/oci_api_key.pem
```

---

## Região OCI incorreta

Sintoma:

```text
404 NotAuthorizedOrNotFound
```

Configuração errada:

```ini
region=us-ashburn-1
```

Configuração correta:

```ini
region=ca-montreal-1
```

---

## Database em NOARCHIVELOG

Sintoma:

```text
Archive Log Mode Check
Status: FAIL
```

Correção:

```sql
shutdown immediate;
startup mount;
alter database archivelog;
alter database open;
```

---

## `\` usado no SQLcl

Sintoma:

```text
Unexpected token
```

Causa:

Uso de:

```text
\
```

para continuar linhas.

Correção:

Executar comandos `rcv` em uma única linha.

---

## Alias case-sensitive

Não funcionou:

```bash
sql -name ORCL_rcv_conn
```

Funcionou:

```bash
sql -name orcl_rcv_conn
```

---

## Compartment OCID incorreto

Sintoma:

```text
CreateProtectedDatabase
404 NotAuthorizedOrNotFound
```

Apesar de:

```text
Archive Log Mode Check       PASS
Database Status Check        PASS
Database Version Check       PASS
Encryption Key Check         PASS
```

O TRACE mostrou:

```text
opcDryRun=true
CreateProtectedDatabase
```

A causa definitiva era:

```text
compartment_id incorreto
```

Depois de corrigir o OCID:

```text
Database is ready to be onboarded to Recovery Service.
```

---

# 37. Comandos principais de operação

## Ver protected database

```text
rcv show database
```

## Ver configuração RMAN

```text
rcv show rman
```

## Ver schedules

```text
rcv show schedule
```

## Ver restore range

```text
rcv show restore_range
```

## Executar full backup

```text
rcv backup database -level 0
```

## Executar incremental

```text
rcv backup database -level 1
```

## Executar checks gerais

```text
rcv run checks
```

## Onboarding prechecks

```text
rcv run checks -group ONBOARDING_PRECHECKS
```

## Real-Time Redo prechecks

```text
rcv run checks -group REALTIME_REDO_PRECHECKS
```

## Habilitar Real-Time Redo

```text
rcv add realtime_redo
```

## Desabilitar Real-Time Redo

```text
rcv remove realtime_redo
```

---

# 38. Habilitação de TRACE

Para aumentar o logging do Fleet Agent:

```text
rcv configure log -log_level TRACE
```

Também foi utilizado debug do OCI Java SDK:

```bash
export JAVA_TOOL_OPTIONS="-Dorg.slf4j.simpleLogger.defaultLogLevel=debug"
```

Ao iniciar SQLcl:

```text
Picked up JAVA_TOOL_OPTIONS:
-Dorg.slf4j.simpleLogger.defaultLogLevel=debug
```

Os logs do Cloud Protect ficaram em:

```text
/u01/app/oracle/rcv/log
```

e:

```text
/u01/app/oracle/rcv/dbs/orcl/log
```

---

# 39. Diretórios importantes

## Oracle Home

```text
/u01/app/oracle/product/19c/dbhome_1
```

## TDE Wallet

```text
/u01/app/oracle/admin/ORCL/wallet/tde
```

## Server SEPS Wallet

```text
/u01/app/oracle/admin/ORCL/wallet/server_seps
```

## Cloud Protect metadata

```text
/u01/app/oracle/rcv
```

## Cloud Protect database metadata

```text
/u01/app/oracle/rcv/dbs/orcl
```

## Cloud Protect logs

```text
/u01/app/oracle/rcv/dbs/orcl/log
```

## SBT Library

```text
/u01/app/oracle/product/19c/dbhome_1/lib/libra.so
```

---

# 40. Segurança antes de publicar no GitHub

Antes de publicar esta documentação em um repositório público, substituir por placeholders:

```text
<TENANCY_OCID>
<USER_OCID>
<COMPARTMENT_OCID>
<VCN_OCID>
<SUBNET_OCID>
<RECOVERY_SERVICE_SUBNET_OCID>
<PROTECTION_POLICY_OCID>
<PROTECTED_DATABASE_OCID>
<FINGERPRINT>
<WALLET_PASSWORD>
```

Nunca publicar:

```text
oci_api_key.pem
passwords
wallet passwords
private keys
API signing private keys
Authorization headers
tokens
```

Também é recomendável mascarar:

```text
VPC User
DBIDs
full OCIDs
internal hostnames
private IP addresses
```

quando não forem necessários para explicar o procedimento.
