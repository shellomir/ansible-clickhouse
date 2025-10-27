# Ansible Role to Install and Configure ClickHouse Server and Keeper

## How to Use

First define at least minimally required [Role Variables](#role-variables)

### Example Inventory section

```yaml
clickhouse_cluster:
  children:
    clickhouse_server_nodes:
      hosts:
        clickhouse-server-1:
          ansible_host: 192.168.1.11
        clickhouse-server-2:
          ansible_host: 192.168.1.12
        clickhouse-server-3:
          ansible_host: 192.168.1.13
    clickhouse_keeper_nodes:
      hosts:
        clickhouse-keeper-1:
          clickhouse_keeper_server_id: 1
          ansible_host: 192.168.1.21
        clickhouse-keeper-2:
          clickhouse_keeper_server_id: 2
          ansible_host: 192.168.1.22
        clickhouse-keeper-3:
          clickhouse_keeper_server_id: 3
          ansible_host: 192.168.1.23
```

## Example Playbook

```yaml
- name: Configure ClickHouse Cluster
  hosts: clickhouse_cluster
  become: true
  tasks:
    - name: Include ClickHouse Role
      ansible.builtin.include_role:
        name: clickhouse
      tags:
        - clickhouse_preflight
        - clickhouse_preflight_os_verification
        - clickhouse_preflight_users_groups
        - clickhouse_preflight_directories
        - clickhouse_preflight_packages
        - clickhouse_install
        - clickhouse_install_repository
        - clickhouse_install_packages
        - clickhouse_configure
        - clickhouse_configure_keeper
        - clickhouse_configure_server
        - clickhouse_verify
        - clickhouse_verify_keeper
        - clickhouse_verify_server
```

> Full list of tags is provided here. You can drop the ones you don't need
> or all of them if you want to run the full role

## Requirements

- **Operating System**: RHEL/Rocky Linux/AlmaLinux 9.x
- **Ansible**: 2.9 or higher
- **Python**: 3.6 or higher on target hosts
- **Network**: All nodes must be able to communicate with each other
- **Resources**: Minimum 2GB RAM, 2 CPU cores per node recommended

## Role Variables

The following variables must be defined:

- `clickhouse_keeper_server_id` must be set for each Keeper node via
  host_vars (values: 1, 2, 3, etc.)
- `clickhouse_server_nodes` and `clickhouse_keeper_nodes` subgroups must
  be present in inventory file

The rest of the variables are optional and have
[default values](defaults/main.yml)

### Key Configuration Variables

#### ClickHouse Keeper Settings

```yaml
# Network configuration
clickhouse_keeper_tcp_port: 9181
clickhouse_keeper_internal_communication_port: 9234
clickhouse_keeper_listen_host: 0.0.0.0

# Raft consensus settings
clickhouse_keeper_raft_heartbeat_interval_ms: 500
clickhouse_keeper_raft_election_timeout_lower_bound_ms: 1000
clickhouse_keeper_raft_election_timeout_upper_bound_ms: 2000

# Storage paths
clickhouse_keeper_data_base_path: /var/lib/clickhouse-keeper
clickhouse_keeper_log_dir: /var/log/clickhouse-keeper

# Prometheus metrics
clickhouse_keeper_prometheus_enabled: true
clickhouse_keeper_prometheus_port: 9363
```

#### ClickHouse Server Settings

```yaml
# Network configuration
clickhouse_server_http_port: 8123
clickhouse_server_tcp_port: 9000
clickhouse_server_listen_host: 0.0.0.0

# Cluster configuration
clickhouse_server_cluster_name: clickhouse_cluster
clickhouse_server_cluster_user: clikhouse_cluster_user
clickhouse_server_cluster_password: my_secure_password

# Storage paths
clickhouse_server_data_base_path: /var/lib/clickhouse
clickhouse_server_log_dir: /var/log/clickhouse-server

# Macros for replication
clickhouse_server_macros_shard: "01"
clickhouse_server_macros_replica: "{{ ansible_hostname }}"
```

#### Users, Profiles, and Quotas

```yaml
# User configuration
clickhouse_server_users:
  - name: default
    password: "" # Empty for testing, use SHA256 hash in production
    networks:
      - "::1"
      - "127.0.0.1"
    profile: default
    quota: default
    access_management: true

# Profile configuration (resource limits)
clickhouse_server_profiles:
  - name: default
    max_memory_usage: 10000000000 # 10 GB
    max_execution_time: 300 # 5 minutes
    allow_ddl: true

# Quota configuration (rate limiting)
clickhouse_server_quotas:
  - name: default
    intervals:
      - duration: 3600 # 1 hour
        queries: 0 # 0 = unlimited
```

## Actions Sequence

1. [Run Preparation Tasks](tasks/preflight.yml)
   - Verify OS compatibility
   - Install prerequisite packages
   - Create ClickHouse users and groups
   - Create directory structures for data and logs
2. [Install ClickHouse](tasks/install.yml)
   - Add ClickHouse repository
   - Install ClickHouse Keeper packages (on Keeper nodes)
   - Install ClickHouse Server packages (on Server nodes)
3. [Configure Components](tasks/configure.yml)
   - [Configure ClickHouse Keeper](tasks/configure/keeper.yml)
     - Deploy keeper_config.xml
     - Configure Raft consensus cluster
     - Set up systemd service
   - [Configure ClickHouse Server](tasks/configure/server.yml)
     - Deploy server_config.xml
     - Deploy users.xml with access control
     - Configure cluster topology
     - Configure distributed DDL
     - Set up systemd service
4. [Verify Cluster Health](tasks/verify.yml)
   - [Verify ClickHouse Keeper](tasks/verify/keeper.yml)
     - Check service status
     - Verify TCP port availability
     - Test 'ruok' command response
     - Validate Raft cluster formation (leader/follower)
     - Verify all followers are synced
   - [Verify ClickHouse Server](tasks/verify/server.yml)
     - Check service status
     - Verify HTTP and TCP port availability
     - Test HTTP /ping endpoint
     - Execute query-based health check
     - Verify Keeper connectivity
     - Validate cluster configuration
     - Test inter-server communication
     - Verify distributed DDL path
     - Test database operations (CREATE, INSERT, SELECT, DROP)

## Architecture

### Dual-Mode Operation

The role supports two deployment modes based on inventory group membership:

- **ClickHouse Keeper nodes** (members of `clickhouse_keeper_nodes` group)
  - Provides distributed coordination for ClickHouse clusters
  - Replaces ZooKeeper with native ClickHouse Keeper
  - Runs Raft consensus protocol for high availability
  - Requires odd number of nodes (3, 5, 7) for quorum

- **ClickHouse Server nodes** (members of `clickhouse_server_nodes` group)
  - Database server for OLAP workloads
  - Supports replication and distributed queries
  - Integrates with Keeper cluster for coordination
  - Configured as single shard with multiple replicas by default

### Cluster Topology

The default configuration deploys:

- **1 shard** with **N replicas** (where N = number of server nodes)
- **Internal replication enabled** (automatic data synchronization)
- **Distributed DDL** for cluster-wide schema changes

### Network Ports

| Component         | Port | Protocol | Purpose                             |
| ----------------- | ---- | -------- | ----------------------------------- |
| ClickHouse Keeper | 9181 | TCP      | Client connections                  |
| ClickHouse Keeper | 9234 | TCP      | Internal Raft communication         |
| ClickHouse Keeper | 9363 | HTTP     | Prometheus metrics                  |
| ClickHouse Server | 8123 | HTTP     | HTTP API                            |
| ClickHouse Server | 9000 | TCP      | Native protocol (clickhouse-client) |
| ClickHouse Server | 9004 | TCP      | MySQL protocol compatibility        |
| ClickHouse Server | 9005 | TCP      | PostgreSQL protocol compatibility   |
| ClickHouse Server | 9009 | TCP      | Inter-server HTTP                   |

## Testing

The role includes Molecule tests for full cluster validation:

```bash
# Run full test suite (creates 6 Docker containers)
molecule test

# Deploy and verify without destroying
molecule converge
molecule verify

# Clean up test environment
molecule destroy
```

### Test Environment

The Molecule scenario deploys:

- 3 ClickHouse Server nodes (clickhouse_node_1, clickhouse_node_2,
  clickhouse_node_3)
- 3 ClickHouse Keeper nodes (clickhouse_node_4, clickhouse_node_5,
  clickhouse_node_6)
- AlmaLinux 9.3 Docker image with systemd support

## Security Considerations

### Password Authentication

For production deployments:

```yaml
# Generate SHA256 hash
echo -n "your_password" | sha256sum | awk '{print $1}'

# Use in configuration
clickhouse_server_users:
  - name: admin
    password_sha256_hex: "b5bb9d8014a0f9b1d61e21e796d78dccdf1352f23cd32812f4850b878ae4944c"
    networks:
      - "10.0.0.0/8"
```

### Network Restrictions

```yaml
clickhouse_server_users:
  - name: app_user
    password_sha256_hex: "hash_here"
    networks:
      - "192.168.1.0/24" # Allow only from specific subnet
    profile: readonly
    quota: app_quota
```

### TLS/SSL Configuration

```yaml
# Enable TLS for ClickHouse Server
clickhouse_server_tls_enabled: true
clickhouse_server_https_port: 8443
clickhouse_server_tcp_port_secure: 9440
clickhouse_server_tls_cert_file: /etc/clickhouse-server/tls/server.crt
clickhouse_server_tls_key_file: /etc/clickhouse-server/tls/server.key
```

## Troubleshooting

### Check Service Status

```bash
# ClickHouse Server
systemctl status clickhouse-server
journalctl -u clickhouse-server -f

# ClickHouse Keeper
systemctl status clickhouse-keeper
journalctl -u clickhouse-keeper -f
```

### Verify Cluster Health

```bash
# Check Keeper status
echo ruok | nc localhost 9181  # Should return: imok

# Check Keeper cluster
echo mntr | nc localhost 9181 | grep zk_server_state

# Check Server cluster
clickhouse-client --query "SELECT * FROM system.clusters WHERE cluster = 'clickhouse_cluster'"

# Test Keeper connectivity from Server
clickhouse-client --query "SELECT * FROM system.zookeeper WHERE path = '/'"
```

### Common Issues

**Issue**: Keeper nodes can't form quorum

- Verify all Keeper nodes can reach each other on port 9234
- Check `clickhouse_keeper_server_id` is unique for each node
- Ensure odd number of Keeper nodes (3, 5, 7)

**Issue**: Server can't connect to Keeper

- Verify Keeper nodes are running and healthy
- Check firewall rules allow port 9181
- Validate Keeper addresses in server_config.xml

**Issue**: Replication not working

- Verify `clickhouse_server_cluster_user` and password are correct
- Check inter-server communication on port 9009
- Ensure all servers can resolve each other's hostnames/IPs

## Version Compatibility

- **ClickHouse Version**: 25.9.3.48 (default, configurable via
  `clickhouse_version`)
- **Tested Platforms**: RHEL/Rocky Linux/AlmaLinux 9.x
- **ClickHouse Keeper**: Native replacement for ZooKeeper (recommended)

## See Also

- [ClickHouse Official Documentation](https://clickhouse.com/docs)
- [ClickHouse Keeper Documentation](https://clickhouse.com/docs/en/guides/sre/keeper/clickhouse-keeper)
  (if available)
- [Ansible Galaxy - community.clickhouse](https://galaxy.ansible.com/ui/repo/published/community/clickhouse/)
  For managing databases, tables, and users on deployed clusters

## License

MIT

## Contributors

[Shellomir](https://github.com/shellomir) (Maintainer)
