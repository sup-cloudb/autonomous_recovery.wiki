<html><body>
<!--StartFragment--><html><head></head><body><h1>Oracle Autonomous Recovery Service + Cloud Protect</h1><h2>Oracle Database 19c self-managed em OCI Compute</h2><blockquote><p><strong>Objetivo do laboratório</strong><br>Validar se uma Oracle Database 19c instalada manualmente em uma OCI Compute Instance pode ser protegida pelo <strong>Autonomous Recovery Service via Cloud Protect</strong>, mesmo com os <strong>datafiles não criptografados com TDE</strong>.</p></blockquote><hr><h2>Resultado em uma frase</h2><blockquote><p>✅ <strong>Sim.</strong> O banco foi registrado com sucesso como <strong>Protected Database</strong>, realizou backup Level 0 para o Recovery Service e habilitou <strong>Real-Time Redo</strong>, mantendo os tablespaces com <code>ENCRYPTED = NO</code>.</p></blockquote><hr><h2>Sumário</h2><ul><li><p><a href="#1-arquitetura-do-laborat%C3%B3rio">1. Arquitetura do laboratório</a></p></li><li><p><a href="#2-ambiente">2. Ambiente</a></p></li><li><p><a href="#3-estado-inicial">3. Estado inicial</a></p></li><li><p><a href="#4-configura%C3%A7%C3%A3o-da-tde-wallet">4. Configuração da TDE Wallet</a></p></li><li><p><a href="#5-autologin">5. AUTOLOGIN</a></p></li><li><p><a href="#6-sqlcl-e-cloud-protect-fleet-agent">6. SQLcl e Cloud Protect Fleet Agent</a></p></li><li><p><a href="#7-autentica%C3%A7%C3%A3o-oci">7. Autenticação OCI</a></p></li><li><p><a href="#8-recovery-service-subnet">8. Recovery Service Subnet</a></p></li><li><p><a href="#9-protection-policy">9. Protection Policy</a></p></li><li><p><a href="#10-sysbackup-e-conex%C3%A3o-do-fleet-agent">10. SYSBACKUP e conexão do Fleet Agent</a></p></li><li><p><a href="#11-prechecks">11. Prechecks</a></p></li><li><p><a href="#12-archivelog">12. ARCHIVELOG</a></p></li><li><p><a href="#13-valida%C3%A7%C3%A3o-do-onboarding">13. Validação do onboarding</a></p></li><li><p><a href="#14-registro-da-database">14. Registro da database</a></p></li><li><p><a href="#15-primeiro-backup">15. Primeiro backup</a></p></li><li><p><a href="#16-criptografia-dos-backups">16. Criptografia dos backups</a></p></li><li><p><a href="#17-real-time-redo">17. Real-Time Redo</a></p></li><li><p><a href="#18-schedules">18. Schedules</a></p></li><li><p><a href="#19-troubleshooting">19. Troubleshooting</a></p></li><li><p><a href="#20-resultado-final">20. Resultado final</a></p></li><li><p><a href="#21-comandos-%C3%BAteis">21. Comandos úteis</a></p></li><li><p><a href="#22-seguran%C3%A7a">22. Segurança</a></p></li></ul><hr><h1>1. Arquitetura do laboratório</h1><pre><code class="language-text">OCI Compute Instance
└── Oracle Database 19.29
    ├── CDB: ORCL
    ├── PDB: ORCLPDB
    ├── Datafiles sem TDE
    ├── TDE Wallet OPEN/AUTOLOGIN
    ├── SQLcl 26.2
    └── Cloud Protect Fleet Agent
            │
            │ RMAN / libra.so
            │
            ▼
    Autonomous Recovery Service
    ├── Protected Database
    ├── Bronze Policy — 14 dias
    ├── Level 0 Backup
    └── Real-Time Redo
</code></pre><hr><h1>2. Ambiente</h1>
Componente | Valor
-- | --
Oracle Database | 19c Enterprise Edition
RU | 19.29.0.0.0
DB Unique Name | ORCL
PDB | ORCLPDB
Sistema operacional | Oracle Linux 8.10
SQLcl | 26.2.1
Região OCI | ca-montreal-1
Recovery Service Policy | Bronze
Retenção | 14 dias

<hr><h1>21. Comandos úteis</h1><h2>Status da database</h2><pre><code class="language-text">rcv show database
</code></pre><h2>RMAN settings</h2><pre><code class="language-text">rcv show rman
</code></pre><h2>Schedules</h2><pre><code class="language-text">rcv show schedule
</code></pre><h2>Restore range</h2><pre><code class="language-text">rcv show restore_range
</code></pre><h2>Backup Level 0</h2><pre><code class="language-text">rcv backup database -level 0
</code></pre><h2>Backup Level 1</h2><pre><code class="language-text">rcv backup database -level 1
</code></pre><h2>Health checks</h2><pre><code class="language-text">rcv run checks
</code></pre><h2>Onboarding prechecks</h2><pre><code class="language-text">rcv run checks -group ONBOARDING_PRECHECKS
</code></pre><h2>Real-Time Redo prechecks</h2><pre><code class="language-text">rcv run checks -group REALTIME_REDO_PRECHECKS
</code></pre><h2>Habilitar Real-Time Redo</h2><pre><code class="language-text">rcv add realtime_redo
</code></pre><h2>Remover Real-Time Redo</h2><pre><code class="language-text">rcv remove realtime_redo
</code></pre><h2>TRACE</h2><pre><code class="language-text">rcv configure log -log_level TRACE
</code></pre><h2>OCI Java SDK DEBUG</h2><pre><code class="language-bash">export JAVA_TOOL_OPTIONS="-Dorg.slf4j.simpleLogger.defaultLogLevel=debug"
</code></pre><hr><h1>22. Segurança</h1><p>Antes de publicar em um GitHub público, substitua:</p><pre><code class="language-text">&lt;TENANCY_OCID&gt;
&lt;USER_OCID&gt;
&lt;COMPARTMENT_OCID&gt;
&lt;VCN_OCID&gt;
&lt;SUBNET_OCID&gt;
&lt;RECOVERY_SERVICE_SUBNET_OCID&gt;
&lt;PROTECTION_POLICY_OCID&gt;
&lt;PROTECTED_DATABASE_OCID&gt;
&lt;FINGERPRINT&gt;
&lt;WALLET_PASSWORD&gt;
</code></pre><p>Nunca publique:</p><pre><code class="language-text">oci_api_key.pem
private keys
wallet passwords
API signing keys
Authorization headers
tokens
</code></pre><hr><h1>Conclusão</h1><p>Este laboratório demonstrou com sucesso o fluxo:</p><pre><code class="language-text">Oracle Database 19.29
self-managed em OCI Compute
        │
        │ Datafiles ENCRYPTED = NO
        │ TDE Wallet OPEN/AUTOLOGIN
        ▼
Cloud Protect Fleet Agent
        │
        │ RMAN / libra.so
        ▼
Autonomous Recovery Service
        │
        ├── Protected Database Active
        ├── Bronze — 14 dias
        ├── Level 0 Backup
        └── Real-Time Redo
</code></pre><blockquote><p><strong>Conclusão prática:</strong> neste laboratório, não foi necessário criptografar previamente os datafiles com TDE para que o Cloud Protect registrasse a database e realizasse a proteção no Autonomous Recovery Service.</p></blockquote></body></html><!--EndFragment-->
</body>
</html># Oracle Autonomous Recovery Service + Cloud Protect

## Oracle Database 19c self-managed em OCI Compute

> **Objetivo do laboratório**
> Validar se uma Oracle Database 19c instalada manualmente em uma OCI Compute Instance pode ser protegida pelo **Autonomous Recovery Service via Cloud Protect**, mesmo com os **datafiles não criptografados com TDE**.

---

## Resultado em uma frase

> ✅ **Sim.** O banco foi registrado com sucesso como **Protected Database**, realizou backup Level 0 para o Recovery Service e habilitou **Real-Time Redo**, mantendo os tablespaces com `ENCRYPTED = NO`.

---

## Sumário

* [[1. Arquitetura do laboratório](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#1-arquitetura-do-laborat%C3%B3rio)](#1-arquitetura-do-laboratório)
* [[2. Ambiente](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#2-ambiente)](#2-ambiente)
* [[3. Estado inicial](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#3-estado-inicial)](#3-estado-inicial)
* [[4. Configuração da TDE Wallet](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#4-configura%C3%A7%C3%A3o-da-tde-wallet)](#4-configuração-da-tde-wallet)
* [[5. AUTOLOGIN](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#5-autologin)](#5-autologin)
* [[6. SQLcl e Cloud Protect Fleet Agent](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#6-sqlcl-e-cloud-protect-fleet-agent)](#6-sqlcl-e-cloud-protect-fleet-agent)
* [[7. Autenticação OCI](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#7-autentica%C3%A7%C3%A3o-oci)](#7-autenticação-oci)
* [[8. Recovery Service Subnet](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#8-recovery-service-subnet)](#8-recovery-service-subnet)
* [[9. Protection Policy](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#9-protection-policy)](#9-protection-policy)
* [[10. SYSBACKUP e conexão do Fleet Agent](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#10-sysbackup-e-conex%C3%A3o-do-fleet-agent)](#10-sysbackup-e-conexão-do-fleet-agent)
* [[11. Prechecks](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#11-prechecks)](#11-prechecks)
* [[12. ARCHIVELOG](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#12-archivelog)](#12-archivelog)
* [[13. Validação do onboarding](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#13-valida%C3%A7%C3%A3o-do-onboarding)](#13-validação-do-onboarding)
* [[14. Registro da database](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#14-registro-da-database)](#14-registro-da-database)
* [[15. Primeiro backup](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#15-primeiro-backup)](#15-primeiro-backup)
* [[16. Criptografia dos backups](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#16-criptografia-dos-backups)](#16-criptografia-dos-backups)
* [[17. Real-Time Redo](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#17-real-time-redo)](#17-real-time-redo)
* [[18. Schedules](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#18-schedules)](#18-schedules)
* [[19. Troubleshooting](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#19-troubleshooting)](#19-troubleshooting)
* [[20. Resultado final](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#20-resultado-final)](#20-resultado-final)
* [[21. Comandos úteis](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#21-comandos-%C3%BAteis)](#21-comandos-úteis)
* [[22. Segurança](https://github.com/sup-cloudb/autonomous_recovery/wiki/Oracle-Autonomous-Recovery-Service-com-Cloud-Protect-%E2%80%94-Oracle-Database-19c-em-OCI-Compute/_edit#22-seguran%C3%A7a)](#22-segurança)

---

# 1. Arquitetura do laboratório

```text
OCI Compute Instance
└── Oracle Database 19.29
    ├── CDB: ORCL
    ├── PDB: ORCLPDB
    ├── Datafiles sem TDE
    ├── TDE Wallet OPEN/AUTOLOGIN
    ├── SQLcl 26.2
    └── Cloud Protect Fleet Agent
            │
            │ RMAN / libra.so
            │
            ▼
    Autonomous Recovery Service
    ├── Protected Database
    ├── Bronze Policy — 14 dias
    ├── Level 0 Backup
    └── Real-Time Redo
```

---

# 2. Ambiente

| Componente              | Valor                  |
| ----------------------- | ---------------------- |
| Oracle Database         | 19c Enterprise Edition |
| RU                      | 19.29.0.0.0            |
| DB Unique Name          | `ORCL`                 |
| PDB                     | `ORCLPDB`              |
| Sistema operacional     | Oracle Linux 8.10      |
| SQLcl                   | 26.2.1                 |
| Região OCI              | `ca-montreal-1`        |
| Recovery Service Policy | Bronze                 |
| Retenção                | 14 dias                |

---

# 3. Estado inicial

## Datafiles não criptografados

```sql
SELECT con_id,
       tablespace_name,
       encrypted
FROM cdb_tablespaces
ORDER BY con_id, tablespace_name;
```

Resultado:

```text
SYSTEM      NO
SYSAUX      NO
TEMP        NO
UNDOTBS1    NO
USERS       NO
```

> ✅ Esse estado foi mantido durante todo o laboratório.

---

## TDE Wallet inicialmente indisponível

```sql
SELECT con_id,
       status,
       wallet_type,
       wrl_type,
       wrl_parameter
FROM v$encryption_wallet
ORDER BY con_id;
```

Estado inicial:

```text
STATUS          WALLET_TYPE
--------------- -----------
NOT_AVAILABLE   UNKNOWN
```

Wallet location:

```text
/u01/app/oracle/admin/ORCL/wallet
```

---

# 4. Configuração da TDE Wallet

Configuração utilizada:

```text
WALLET_ROOT=/u01/app/oracle/admin/ORCL/wallet
```

```text
TDE_CONFIGURATION=KEYSTORE_CONFIGURATION=FILE
```

O keystore foi criado em:

```text
/u01/app/oracle/admin/ORCL/wallet/tde
```

Arquivos:

```text
ewallet.p12
ewallet_2026081718424919_recovery_service_test.p12
```

---

## TDE Master Keys

Validação:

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
CON_ID = 1
CON_ID = 3
```

> ✅ As master keys foram criadas antes do onboarding e antes do primeiro backup.

---

# 5. AUTOLOGIN

Criação:

```sql
ADMINISTER KEY MANAGEMENT
CREATE AUTO_LOGIN KEYSTORE
FROM KEYSTORE '/u01/app/oracle/admin/ORCL/wallet/tde'
IDENTIFIED BY "<WALLET_PASSWORD>";
```

Arquivo criado:

```text
cwallet.sso
```

---

## Validação após restart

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

> ✅ Wallet abrindo automaticamente após restart.

---

# 6. SQLcl e Cloud Protect Fleet Agent

## Problema inicial

SQLcl antigo:

```text
SQLcl 21.4
```

Resultado:

```text
rcv
Unknown Command
```

---

## Após atualização

```bash
sql -version
```

Resultado:

```text
SQLcl: Release 26.2.1
```

O comando passou a funcionar:

```text
HELP RCV
```

---

## Biblioteca SBT

```bash
ls -l $ORACLE_HOME/lib/libra.so
```

Resultado:

```text
/u01/app/oracle/product/19c/dbhome_1/lib/libra.so
```

> ✅ `libra.so` disponível no Oracle Home.

---

# 7. Autenticação OCI

Estrutura:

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

Exemplo:

```ini
[DEFAULT]
user=<USER_OCID>
fingerprint=<FINGERPRINT>
tenancy=<TENANCY_OCID>
region=ca-montreal-1
key_file=/home/oracle/.oci/oci_api_key.pem
```

---

## Configuração no Fleet Agent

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

## Atenção à região

Configuração incorreta inicial:

```ini
region=us-ashburn-1
```

Configuração correta:

```ini
region=ca-montreal-1
```

> ⚠️ Recovery Service é regional. O `config` OCI precisa apontar para a mesma região dos recursos.

---

# 8. Recovery Service Subnet

Recurso utilizado:

| Item   | Valor           |
| ------ | --------------- |
| Nome   | `recovery_sub`  |
| Região | `ca-montreal-1` |
| Estado | `Active`        |

Validação:

```text
rcv show recovery_service_subnet -id <RECOVERY_SERVICE_SUBNET_OCID>
```

Resultado:

```text
Lifecycle State: Active
```

---

# 9. Protection Policy

Policy utilizada:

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

# 10. SYSBACKUP e conexão do Fleet Agent

Criação:

```text
rcv add sysbackup_user -db_unique_name ORCL -oracle_home /u01/app/oracle/product/19c/dbhome_1 -oracle_sid ORCL
```

Resultado:

```text
rcv add sysbackup_user completed successfully
```

Conexão criada:

```bash
sql -name orcl_rcv_conn
```

> ⚠️ O alias foi criado em minúsculas.

---

# 11. Prechecks

```text
rcv run checks -group ONBOARDING_PRECHECKS
```

Resultado final:

| Check                       | Status |
| --------------------------- | ------ |
| Archive Log Mode Check      | ✅ PASS |
| Backup Tape IO Slaves Check | ✅ PASS |
| Database Status Check       | ✅ PASS |
| Database Version Check      | ✅ PASS |
| Encryption Key Check        | ✅ PASS |

O ponto principal:

```text
Encryption Key Check
Status: PASS
```

Mesmo com:

```text
Datafiles ENCRYPTED = NO
```

---

# 12. ARCHIVELOG

Inicialmente:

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

Validação:

```sql
archive log list;
```

---

# 13. Validação do onboarding

```text
rcv add database -compartment_id <COMPARTMENT_OCID> -recovery_service_subnets <RECOVERY_SERVICE_SUBNET_OCID> -protection_policy_id <BRONZE_POLICY_OCID> -validate
```

Resultado final:

```text
Database is ready to be onboarded to Recovery Service.
rcv add database completed successfully
```

---

# 14. Registro da database

Mesmo comando, sem `-validate`:

```text
rcv add database -compartment_id <COMPARTMENT_OCID> -recovery_service_subnets <RECOVERY_SERVICE_SUBNET_OCID> -protection_policy_id <BRONZE_POLICY_OCID>
```

Etapas executadas:

1. Prechecks
2. Inicialização do metadata directory
3. Onboarding no Recovery Service
4. Atualização da configuração do cliente
5. Registro no recovery catalog
6. Configuração do RMAN
7. Backup do controlfile
8. Salvamento de metadata
9. Criação dos schedules

Resultado:

```text
rcv add database completed successfully
```

---

## Protected Database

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
```

---

# 15. Primeiro backup

```text
rcv backup database -level 0
```

Resultado:

```text
rcv backup database completed successfully
```

---

## Validação no RMAN

```rman
LIST BACKUP OF DATABASE;
```

Resultado:

```text
Device Type: SBT_TAPE
Media: Recovery Appliance (ORCL)
```

---

# 16. Criptografia dos backups

## Configuração RMAN tradicional

```rman
show all;
```

Resultado:

```text
CONFIGURE ENCRYPTION FOR DATABASE ON;
CONFIGURE ENCRYPTION ALGORITHM 'AES128';
```

---

## Configuração do Cloud Protect

```text
rcv show rman
```

Resultado relevante:

```text
lib_ra_location                 /u01/app/oracle/product/19c/dbhome_1/lib/libra.so
encryption_algorithm            AES256
archive_log_backup_interval     3600
```

---

## Backup pieces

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

| Tipo                   | ENCRYPTED |
| ---------------------- | --------- |
| Archive Log            | `YES`     |
| Controlfile / metadata | `YES`     |
| Datafile Level 0       | `NO`      |

Exemplos:

```text
CE_ARCH_BP_*      YES
TAG*              YES
CE_L0_DB_BP_*     NO
```

> ⚠️ `ENCRYPTED=NO` para os Level 0 não deve ser interpretado automaticamente como “armazenado em plaintext”. O fluxo Recovery Appliance / Recovery Service utiliza mecanismos específicos via SBT/libra.

---

## TDE Master Keys

Nenhuma nova master key foi criada durante o backup.

Consulta:

```sql
SELECT con_id,
       key_id,
       creation_time,
       activation_time
FROM v$encryption_keys
ORDER BY creation_time;
```

As keys existentes eram anteriores ao onboarding.

---

# 17. Real-Time Redo

Habilitação:

```text
rcv add realtime_redo
```

O Fleet Agent executou:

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
Please restart the database to finish enabling real-time redo
```

Restart:

```sql
shutdown immediate;
startup;
```

---

## Validação

```text
rcv show database
```

Resultado:

```text
Real-time Redo: true
```

---

## Prechecks

```text
rcv run checks -group REALTIME_REDO_PRECHECKS
```

Resultado:

| Check                    | Status    |
| ------------------------ | --------- |
| ASM Wallet Check         | ⏭ SKIPPED |
| Redo Transport User      | ✅ PASS    |
| Server Seps Wallet Check | ✅ PASS    |
| Wallet Root Setup        | ✅ PASS    |

```text
All checks passed.
```

---

# 18. Schedules

```text
rcv show schedule
```

## Backup task poller

```text
Name:    orcl_rcv_backup
Cron:    0 8/15 * * * ?
Payload: RCV FETCH TASK -SCHEDULED
```

Isso significa que o Fleet Agent consulta o control plane aproximadamente a cada **15 minutos**.

> Isso não significa que um Level 0 ou Level 1 seja executado automaticamente a cada 15 minutos.

---

## Rotação de credenciais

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

---

## Archive log backup interval

```text
rcv show rman
```

Resultado:

```text
archive_log_backup_interval = 3600
```

Logo:

```text
3600 segundos = 60 minutos
```

---

## Arquitetura de proteção de redo

```text
ORCL
 │
 ├── Real-Time Redo ───────────────► Recovery Service
 │
 └── Archived Logs
       └── Backup a cada 60 minutos
```

---

# 19. Troubleshooting

## `rcv` não reconhecido

**Erro**

```text
Unknown Command
```

**Causa**

SQLcl antigo.

**Solução**

Atualizar SQLcl.

---

## `RCV-00230` no OCI config

**Erro**

```text
Failed to update permissions for file ...
```

**Causa**

```ini
key_file=/home/oracle/.oci/oci_api_key.pem # TODO
```

**Solução**

```ini
key_file=/home/oracle/.oci/oci_api_key.pem
```

---

## Região incorreta

**Sintoma**

```text
404 NotAuthorizedOrNotFound
```

**Errado**

```ini
region=us-ashburn-1
```

**Correto**

```ini
region=ca-montreal-1
```

---

## NOARCHIVELOG

**Erro**

```text
Archive Log Mode Check
Status: FAIL
```

**Solução**

```sql
shutdown immediate;
startup mount;
alter database archivelog;
alter database open;
```

---

## Uso de `\` no SQLcl

**Erro**

```text
Unexpected token
```

**Causa**

Uso de `\` como continuação de linha.

**Solução**

Executar o comando `rcv` em uma única linha.

---

## Alias incorreto

Não funcionou:

```bash
sql -name ORCL_rcv_conn
```

Funcionou:

```bash
sql -name orcl_rcv_conn
```

---

## `CreateProtectedDatabase` retornando 404

**Sintoma**

```text
CreateProtectedDatabase
404 NotAuthorizedOrNotFound
```

Mesmo com todos os prechecks passando.

O problema real era:

```text
compartment_id incorreto
```

Depois da correção:

```text
Database is ready to be onboarded to Recovery Service.
```

---

# 20. Resultado final

| Item                     | Resultado                  |
| ------------------------ | -------------------------- |
| Oracle Database          | 19.29                      |
| OCI Compute self-managed | ✅ Funcionou no laboratório |
| Cloud Protect            | ✅                          |
| SQLcl                    | 26.2                       |
| Protected Database       | ✅ Active                   |
| Bronze Policy            | ✅ 14 dias                  |
| TDE Wallet               | ✅ OPEN / AUTOLOGIN         |
| TDE Master Keys          | ✅                          |
| Datafiles criptografados | ❌ Não                      |
| Encryption Key Check     | ✅ PASS                     |
| ARCHIVELOG               | ✅                          |
| Level 0 Backup           | ✅ SUCCESS                  |
| Real-Time Redo           | ✅ true                     |
| Archive Log Backup       | ✅ 60 min                   |
| Recovery Service Region  | `ca-montreal-1`            |

---

# 21. Comandos úteis

## Status da database

```text
rcv show database
```

## RMAN settings

```text
rcv show rman
```

## Schedules

```text
rcv show schedule
```

## Restore range

```text
rcv show restore_range
```

## Backup Level 0

```text
rcv backup database -level 0
```

## Backup Level 1

```text
rcv backup database -level 1
```

## Health checks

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

## Remover Real-Time Redo

```text
rcv remove realtime_redo
```

## TRACE

```text
rcv configure log -log_level TRACE
```

## OCI Java SDK DEBUG

```bash
export JAVA_TOOL_OPTIONS="-Dorg.slf4j.simpleLogger.defaultLogLevel=debug"
```

---

# 22. Segurança

Antes de publicar em um GitHub público, substitua:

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

Nunca publique:

```text
oci_api_key.pem
private keys
wallet passwords
API signing keys
Authorization headers
tokens
```

---

# Conclusão

Este laboratório demonstrou com sucesso o fluxo:

```text
Oracle Database 19.29
self-managed em OCI Compute
        │
        │ Datafiles ENCRYPTED = NO
        │ TDE Wallet OPEN/AUTOLOGIN
        ▼
Cloud Protect Fleet Agent
        │
        │ RMAN / libra.so
        ▼
Autonomous Recovery Service
        │
        ├── Protected Database Active
        ├── Bronze — 14 dias
        ├── Level 0 Backup
        └── Real-Time Redo
```

> **Conclusão prática:** neste laboratório, não foi necessário criptografar previamente os datafiles com TDE para que o Cloud Protect registrasse a database e realizasse a proteção no Autonomous Recovery Service.