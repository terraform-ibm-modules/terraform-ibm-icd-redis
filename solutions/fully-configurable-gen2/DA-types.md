# Configuring complex inputs in Databases for Redis (gen2)

Several optional input variables in the IBM Cloud [Databases for Redis deployable architecture](https://cloud.ibm.com/catalog#deployable_architecture) use complex object types. You specify these inputs when you configure deployable architecture.

- [Service credentials](#svc-credential-name) (`service_credential_names`)
- [Service credential secrets](#service-credential-secrets) (`service_credential_secrets`)
- [Configuration](#configuration) (`configuration`)

## Service credentials <a name="svc-credential-name"></a>

You can specify a set of IAM credentials to connect to the database with the `service_credential_names` input variable. Include a resource key name and IAM service role, and optionally set the endpoint type (`private` or `public`) for each key. Each role provides a specific level of access to the database. For more information, see [Adding and viewing credentials](https://cloud.ibm.com/docs/account?topic=account-service_credentials&interface=ui). If you want to add service credentials to secret manager and to allow secret manager to manage it, you should use `service_credential_secrets` , see [Service credential secrets](#service-credential-secrets)

- Variable name: `service_credential_names`.
- Type: A list of objects that represent resource keys.
- Default value: An empty list (`[]`).

### Options for service_credential_names

- `name` (required): A unique human-readable name that identifies this resource key.
- `role` (optional, default = `Writer`): The IAM service role assigned to the credential. Valid values are `Manager`, `Writer` and `Reader`.
- `endpoint` (optional, default = `private`): The endpoint type for the resource key. Valid values are `private` and `public`.

### Example service credentials

```hcl
[
  {
    "name": "redis-manager-resource-key",
    "role": "Manager",
    "endpoint": "private"
  },
  {
    "name": "redis-reader-resource-key",
    "role": "Reader",
    "endpoint": "private"
  },
  {
    "name": "redis-writer-resource-key",
    "role": "Writer"
  }
]
```

## Service credential secrets <a name="service-credential-secrets"></a>

When you add an IBM Database for Redis deployable architecture from the IBM Cloud catalog to IBM Cloud Project , you can configure service credentials. In edit mode for the projects configuration, from the configure panel click the optional tab.

To enter a custom value, use the edit action to open the "Edit Array" panel. Add the service credential secrets configurations to the array here.

In the configuration, specify the secret group name, whether it already exists or will be created and include all the necessary service credential secrets that need to be created within that secret group.

 [Learn more](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/data-sources/sm_service_credentials_secret) about service credential secrets.

- Variable name: `service_credential_secrets`.
- Type: A list of objects that represent a service credential secret groups and secrets
- Default value: An empty list (`[]`)

### Options for service_credential_secrets

- `secret_group_name` (required): A unique human-readable name that identifies this service credential secret group.
- `secret_group_description` (optional, default = `null`): A human-readable description for this secret group.
- `existing_secret_group`: (optional, default = `false`): Set to true, if secret group name provided in the variable `secret_group_name` already exists.
- `service_credentials`: (optional, default = `[]`): A list of object that represents a service credential secret.

#### Options for service_credentials

- `secret_name`: (required): A unique human-readable name of the secret to create.
- `service_credentials_source_service_role_crn`: (required): The CRN of the role to give the service credential in the IBM Cloud Database service. Service credentials role CRNs can be found at <https://cloud.ibm.com/iam/roles>, select the IBM Cloud Database and select the role.
- `secret_labels`: (optional, default = `[]`): Labels of the secret to create. Up to 30 labels can be created. Labels can be 2 - 30 characters, including spaces. Special characters that are not permitted include the angled brackets (<>), comma (,), colon (:), ampersand (&), and vertical pipe character (|).
- `secret_auto_rotation`: (optional, default = `true`): Whether to configure automatic rotation of service credential.
- `secret_auto_rotation_unit`: (optional, default = `day`): Specifies the unit of time for rotation of a secret. Acceptable values are `day` or `month`.
- `secret_auto_rotation_interval`: (optional, default = `89`): Specifies the rotation interval for the rotation unit.
- `service_credentials_ttl`: (optional, default = `7776000`): The time-to-live (TTL) to assign to generated service credentials (in seconds).
- `service_credential_secret_description`: (optional, default = `null`): Description of the secret to create.

The following example includes all the configuration options for four service credentials and two secret groups.

```hcl
[
  {
    "secret_group_name": "sg-1"
    "existing_secret_group": true
    "service_credentials": [                                              # pragma: allowlist secret
      {
        "secret_name": "cred-1"
        "service_credentials_source_service_role_crn":  "crn:v1:bluemix:public:iam::::role:Writer"
        "secret_labels": ["test-editor-1", "test-editor-2"]
        "secret_auto_rotation": true
        "secret_auto_rotation_unit": "day"
        "secret_auto_rotation_interval": 89
        "service_credentials_ttl": 7776000
        "service_credential_secret_description": "sample description"
      },
      {
        "secret_name": "cred-2"
        "service_credentials_source_service_role_crn": "crn:v1:bluemix:public:iam::::role:Reader"
      }
    ]
  },
  {
    "secret_group_name": "sg-2"
    "service_credentials": [                                              # pragma: allowlist secret
      {
        "secret_name": "cred-3"
        "service_credentials_source_service_role_crn": "crn:v1:bluemix:public:iam::::role:Manager"
      }
    ]
  }
]
```

## Configuration  <a name="configuration"></a>

The Configuration variable tunes the Redis database to suit different use cases. For more information, see [Configuration](https://cloud.ibm.com/docs/databases-for-redis-gen2?topic=databases-for-redis-gen2-changing-configuration).

- Variable name: `configuration`
- Type: An object with `maxmemory`, `maxmemory-policy`, `appendonly`, `maxmemory-samples` and `stop-writes-on-bgsave-error` attributes

### Options for configuration

The configuration object contains the following options. All options are optional.

- `maxmemory`: Determines the amount of data that you can store in Redis. Set as a percentage of the deployment's available memory. (default: `80`% of a data node's available memory).
- `maxmemory-policy`: Determines eviction behavior when the `maxmemory` limit is reached. [Learn more](https://cloud.ibm.com/docs/databases-for-redis-gen2?topic=databases-for-redis-gen2-redis-cache#redis-cache-maxmemory-policy) (default: `noeviction`). Valid values: `noeviction`, `allkeys-lru`, `allkeys-lfu`, `allkeys-random`, `volatile-lru`, `volatile-lfu`, `volatile-random`, `volatile-ttl`.
- `appendonly`: Enables or disables Redis persistence. If you are caching data, set this value to `no`. (default: `yes`).
- `maxmemory-samples`: Tunes the approximated LRU eviction algorithm when Redis is configured as a cache. Higher values give a more accurate approximation at the cost of more CPU. [Learn more](https://cloud.ibm.com/docs/databases-for-redis-gen2?topic=databases-for-redis-gen2-redis-cache#redis-cache-other-settings) (default: `5`).
- `stop-writes-on-bgsave-error`: Redis stops accepting writes if it detects an unsuccessful backup snapshot. For caching, you can set to `no`. (default: `yes`).

### Example configuration

The following example shows values for the `configuration` input.

```hcl
{
    "maxmemory": 80,
    "maxmemory-policy": "noeviction",
    "appendonly": "yes",
    "maxmemory-samples": 5,
    "stop-writes-on-bgsave-error": "yes"
}
```
