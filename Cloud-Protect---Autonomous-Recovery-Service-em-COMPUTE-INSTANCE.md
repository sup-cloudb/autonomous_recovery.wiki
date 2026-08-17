<html><body>
<!--StartFragment--><html><head></head><body><h1>Cloud Protect + Autonomous Recovery Service — Runbook</h1><h2>1. Preparar diretórios da wallet</h2><pre><code class="language-bash">mkdir -p /u01/app/oracle/admin/ORCL/wallet/tde
mkdir -p /u01/app/oracle/admin/ORCL/wallet/server_seps

chown -R oracle:oinstall /u01/app/oracle/admin/ORCL/wallet
chmod -R 700 /u01/app/oracle/admin/ORCL/wallet
</code></pre><hr><h2>2. Configurar TDE no banco</h2><pre><code class="language-sql">ALTER SYSTEM SET WALLET_ROOT='/u01/app/oracle/admin/ORCL/wallet'
SCOPE=SPFILE;
</code></pre><p>Reinicie:</p><pre><code class="language-sql">shutdown immediate;
startup;
</code></pre><p>Depois:</p><pre><code class="language-sql">ALTER SYSTEM SET TDE_CONFIGURATION='KEYSTORE_CONFIGURATION=FILE'
SCOPE=BOTH;
</code></pre><p>Validar:</p><pre><code class="language-sql">SHOW PARAMETER wallet_root
SHOW PARAMETER tde_configuration
</code></pre><hr><h2>3. Criar o password keystore <code>ewallet.p12</code></h2><p>Conectado como <code>SYSDBA</code> no <code>CDB$ROOT</code>:</p><pre><code class="language-sql">ADMINISTER KEY MANAGEMENT CREATE KEYSTORE
'/u01/app/oracle/admin/ORCL/wallet/tde'
IDENTIFIED BY "&lt;WALLET_PASSWORD&gt;";
</code></pre><p>Confirmar:</p><pre><code class="language-bash">ls -l /u01/app/oracle/admin/ORCL/wallet/tde
</code></pre><p>Esperado:</p><pre><code class="language-text">ewallet.p12
</code></pre><hr><h2>4. Abrir o keystore</h2><pre><code class="language-sql">ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
IDENTIFIED BY "&lt;WALLET_PASSWORD&gt;"
CONTAINER=ALL;
</code></pre><hr><h2>5. Criar a TDE Master Key</h2><pre><code class="language-sql">ADMINISTER KEY MANAGEMENT SET KEY
IDENTIFIED BY "&lt;WALLET_PASSWORD&gt;"
WITH BACKUP USING 'recovery_service_test'
CONTAINER=ALL;
</code></pre><p>Arquivos esperados:</p><pre><code class="language-text">ewallet.p12
ewallet_&lt;timestamp&gt;_recovery_service_test.p12
</code></pre><p>Validar keys:</p><pre><code class="language-sql">SELECT con_id,
       key_id,
       creation_time,
       activation_time
FROM v$encryption_keys
ORDER BY con_id, creation_time;
</code></pre><hr><h2>6. Criar AUTOLOGIN</h2><pre><code class="language-sql">ADMINISTER KEY MANAGEMENT CREATE AUTO_LOGIN KEYSTORE
FROM KEYSTORE '/u01/app/oracle/admin/ORCL/wallet/tde'
IDENTIFIED BY "&lt;WALLET_PASSWORD&gt;";
</code></pre><p>Confirmar:</p><pre><code class="language-bash">ls -l /u01/app/oracle/admin/ORCL/wallet/tde
</code></pre><p>Esperado:</p><pre><code class="language-text">cwallet.sso
ewallet.p12
ewallet_&lt;timestamp&gt;_recovery_service_test.p12
</code></pre><hr><h2>7. Validar AUTOLOGIN após restart</h2><pre><code class="language-sql">shutdown immediate;
startup;
</code></pre><pre><code class="language-sql">SELECT con_id,
       status,
       wallet_type
FROM v$encryption_wallet
ORDER BY con_id;
</code></pre><p>Esperado:</p><pre><code class="language-text">OPEN / AUTOLOGIN
</code></pre><hr><h2>8. Confirmar que os datafiles continuam sem TDE</h2><pre><code class="language-sql">SELECT con_id,
       tablespace_name,
       encrypted
FROM cdb_tablespaces
ORDER BY con_id, tablespace_name;
</code></pre><p>Esperado:</p><pre><code class="language-text">ENCRYPTED = NO
</code></pre><hr><h2>9. Validar <code>libra.so</code></h2><pre><code class="language-bash">ls -l $ORACLE_HOME/lib/libra.so
</code></pre><p>Exemplo:</p><pre><code class="language-text">/u01/app/oracle/product/19c/dbhome_1/lib/libra.so
</code></pre><hr><h2>10. Validar SQLcl</h2><pre><code class="language-bash">sql -version
</code></pre><p>Versão usada no laboratório:</p><pre><code class="language-text">SQLcl 26.2.1
</code></pre><hr><h2>11. Preparar autenticação OCI</h2><pre><code class="language-bash">mkdir -p /home/oracle/.oci
chmod 700 /home/oracle/.oci
</code></pre><p>Arquivos:</p><pre><code class="language-text">/home/oracle/.oci/config
/home/oracle/.oci/oci_api_key.pem
</code></pre><p>Permissões:</p><pre><code class="language-bash">chmod 600 /home/oracle/.oci/config
chmod 600 /home/oracle/.oci/oci_api_key.pem
</code></pre><p>Exemplo:</p><pre><code class="language-ini">[DEFAULT]
user=&lt;USER_OCID&gt;
fingerprint=&lt;FINGERPRINT&gt;
tenancy=&lt;TENANCY_OCID&gt;
region=ca-montreal-1
key_file=/home/oracle/.oci/oci_api_key.pem
</code></pre><p>Configurar:</p><pre><code class="language-text">rcv configure authentication -method api_key -oci_config /home/oracle/.oci/config
</code></pre><p>Validar:</p><pre><code class="language-text">rcv show authentication
</code></pre><hr><h2>12. Validar Recovery Service Subnet</h2><pre><code class="language-text">rcv show recovery_service_subnet -id &lt;RECOVERY_SERVICE_SUBNET_OCID&gt;
</code></pre><p>Esperado:</p><pre><code class="language-text">Lifecycle State: Active
</code></pre><hr><h2>13. Validar Protection Policy</h2><pre><code class="language-text">rcv show protection_policy -id &lt;PROTECTION_POLICY_OCID&gt;
</code></pre><p>No laboratório:</p><pre><code class="language-text">Bronze
Retention: 14 days
</code></pre><hr><h2>14. Criar usuário SYSBACKUP</h2><pre><code class="language-text">rcv add sysbackup_user -db_unique_name ORCL -oracle_home /u01/app/oracle/product/19c/dbhome_1 -oracle_sid ORCL
</code></pre><p>Conectar:</p><pre><code class="language-bash">sql -name orcl_rcv_conn
</code></pre><hr><h2>15. Rodar onboarding prechecks</h2><pre><code class="language-text">rcv run checks -group ONBOARDING_PRECHECKS
</code></pre><p>Esperado:</p><pre><code class="language-text">Archive Log Mode Check       PASS
Backup Tape IO Slaves        PASS
Database Status Check        PASS
Database Version Check       PASS
Encryption Key Check         PASS
</code></pre><hr><h2>16. Habilitar ARCHIVELOG se necessário</h2><pre><code class="language-sql">shutdown immediate;
startup mount;
alter database archivelog;
alter database open;
</code></pre><p>Validar:</p><pre><code class="language-sql">archive log list;
</code></pre><hr><h2>17. Validar onboarding sem criar o recurso</h2><pre><code class="language-text">rcv add database -compartment_id &lt;COMPARTMENT_OCID&gt; -recovery_service_subnets &lt;RECOVERY_SERVICE_SUBNET_OCID&gt; -protection_policy_id &lt;PROTECTION_POLICY_OCID&gt; -validate
</code></pre><p>Esperado:</p><pre><code class="language-text">Database is ready to be onboarded to Recovery Service.
</code></pre><hr><h2>18. Registrar a database</h2><pre><code class="language-text">rcv add database -compartment_id &lt;COMPARTMENT_OCID&gt; -recovery_service_subnets &lt;RECOVERY_SERVICE_SUBNET_OCID&gt; -protection_policy_id &lt;PROTECTION_POLICY_OCID&gt;
</code></pre><p>Validar:</p><pre><code class="language-text">rcv show database
</code></pre><p>Esperado:</p><pre><code class="language-text">Status: Active
Protection Policy: Bronze
Retention Period: 14 days
</code></pre><hr><h2>19. Fazer primeiro backup Level 0</h2><pre><code class="language-text">rcv backup database -level 0
</code></pre><p>Validar no RMAN:</p><pre><code class="language-bash">rman target /
</code></pre><pre><code class="language-rman">LIST BACKUP OF DATABASE;
</code></pre><p>Esperado:</p><pre><code class="language-text">Device Type: SBT_TAPE
Media: Recovery Appliance (ORCL)
</code></pre><hr><h2>20. Ver configuração do Cloud Protect</h2><pre><code class="language-text">rcv show rman
</code></pre><p>Principais parâmetros:</p><pre><code class="language-text">archive_log_backup_interval = 3600
lib_ra_location             = /u01/app/oracle/product/19c/dbhome_1/lib/libra.so
encryption_algorithm        = AES256
</code></pre><hr><h2>21. Ver criptografia das peças</h2><pre><code class="language-sql">SELECT recid,
       device_type,
       encrypted,
       tag,
       completion_time,
       handle
FROM v$backup_piece
WHERE completion_time &gt; sysdate - 1
ORDER BY completion_time DESC;
</code></pre><p>Resultado observado:</p><pre><code class="language-text">CE_ARCH_BP_*     YES
TAG*             YES
CE_L0_DB_BP_*    NO
</code></pre><hr><h2>22. Habilitar Real-Time Redo</h2><pre><code class="language-text">rcv add realtime_redo
</code></pre><p>Depois:</p><pre><code class="language-sql">shutdown immediate;
startup;
</code></pre><p>Validar:</p><pre><code class="language-text">rcv show database
</code></pre><p>Esperado:</p><pre><code class="language-text">Real-time Redo: true
</code></pre><hr><h2>23. Validar Real-Time Redo</h2><pre><code class="language-text">rcv run checks -group REALTIME_REDO_PRECHECKS
</code></pre><p>Esperado:</p><pre><code class="language-text">Redo Transport User       PASS
Server Seps Wallet Check  PASS
Wallet Root Setup         PASS
All checks passed.
</code></pre><hr><h2>24. Ver schedules</h2><pre><code class="language-text">rcv show schedule
</code></pre><p>Principais jobs:</p><pre><code class="language-text">orcl_rcv_backup
orcl_rcv_rotate_vpc_creds
orcl_rcv_remove_logs
</code></pre><p>Exemplo:</p><pre><code class="language-text">Cron: 0 8/15 * * * ?
Payload: RCV FETCH TASK -SCHEDULED
</code></pre><hr><h2>25. Alterar intervalo de archive log backup</h2><p>60 minutos:</p><pre><code class="language-text">rcv configure rman -config_name archive_log_backup_interval -config_value 3600
</code></pre><p>Validar:</p><pre><code class="language-text">rcv show rman
</code></pre><hr><h1>Troubleshooting rápido</h1><h3><code>rcv</code> = Unknown Command</h3><p>Atualizar SQLcl.</p><h3><code>RCV-00230</code></h3><p>Remover comentários da linha:</p><pre><code class="language-ini">key_file=/home/oracle/.oci/oci_api_key.pem
</code></pre><h3>Região errada</h3><p>Usar:</p><pre><code class="language-ini">region=ca-montreal-1
</code></pre><h3><code>Archive Log Mode Check = FAIL</code></h3><p>Habilitar <code>ARCHIVELOG</code>.</p><h3><code>CreateProtectedDatabase 404</code></h3><p>No laboratório a causa foi:</p><pre><code class="language-text">COMPARTMENT_OCID incorreto
</code></pre><h3>Aumentar log</h3><pre><code class="language-text">rcv configure log -log_level TRACE
</code></pre><pre><code class="language-bash">export JAVA_TOOL_OPTIONS="-Dorg.slf4j.simpleLogger.defaultLogLevel=debug"
</code></pre><hr><h1>Diretórios principais</h1>
Uso | Caminho
-- | --
TDE Wallet | /u01/app/oracle/admin/ORCL/wallet/tde
Server SEPS | /u01/app/oracle/admin/ORCL/wallet/server_seps
Cloud Protect | /u01/app/oracle/rcv
Metadata | /u01/app/oracle/rcv/dbs/orcl
Logs | /u01/app/oracle/rcv/dbs/orcl/log
SBT Library | /u01/app/oracle/product/19c/dbhome_1/lib/libra.so

<hr><h1>Checklist final</h1><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> <code>WALLET_ROOT</code> configurado</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> <code>TDE_CONFIGURATION=FILE</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> <code>ewallet.p12</code> criado</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Master Key criada</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> <code>cwallet.sso</code> criado</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Wallet <code>OPEN / AUTOLOGIN</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Datafiles continuam <code>ENCRYPTED=NO</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> <code>libra.so</code> presente</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> SQLcl com <code>rcv</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> OCI authentication funcionando</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Recovery Service Subnet <code>Active</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> SYSBACKUP criado</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> <code>ONBOARDING_PRECHECKS = PASS</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> <code>-validate = PASS</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Protected Database <code>Active</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Level 0 concluído</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Real-Time Redo <code>true</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Real-Time Redo checks <code>PASS</code></p></li></ul></body></html><!--EndFragment-->
</body>
</html>