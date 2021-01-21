DCS (Distributed Configuration Store)

- [ ] Dynamic configuration
- [ ] Local configuration (patroni.yml)。— patronictl reload
- [ ] Environment configuration.

```
#set default location for patroni config file	
	RUN mkdir -p ~/.config/patroni
	RUN ln -s /conf/postgresql/patroni.yml ~/.config/patroni/patronictl.yaml
	
	#set UTF-8 environment for patronictl
	ENV LC_ALL=C.UTF-8
	ENV LANG=C.UTF-8
```

```
curl http://localhost:8008/v2/keys/psql-cluster/ts2/members/ | jq
Export LC_ALL=C.UTF-8
ENV LANG=C.UTF-8

Apt-get install less
mkdir -p ~/.config/patroni
ln -s /data/share/conf/patroni.yml ~/.config/patroni/patronictl.yaml
curl -s -XPATCH -d ‘{"postgresql":{"parameters”:{“max_connections”:”120”}}}’ http://localhost:8008/config | jq .

max_locks_per_transaction=80

patronictl show-config
loop_wait: 10
maximum_lag_on_failover: 1048576
postgresql:
  parameters:
    max_connections: 115
  use_pg_rewind: true
retry_timeout: 30
ttl: 70

patronictl edit-config -p max_connections=300

patronictl -c .yml edit-config -p [‘max_connections=300’, ‘max_locks_per_transaction=64’]
patronictl -c /data/share/conf/patroni.yml edit-config -p max_connections=300
```

PATRONI_CONFIGURATION.  Env parameter

https://patroni.readthedocs.io/en/latest/dynamic_configuration.html
https://blog.dbi-services.com/patroni-operations-changing-parameters/

PostgreSQL 高可用Patroni
DCS: 在集群的全局配置，更改参数需要在 DCS 中或听过API 进行更改。

https://github.com/zalando/patroni/issues/1177. — update max_connection
https://github.com/zalando/patroni/issues/1345
Error reason:
https://github.com/timescale/timescaledb-kubernetes/issues/87


patronictl -c /etc/patroni.yml list

supervisorctl restart patroni'