```
{
  "properties": {
    ".properties.org": {
      "type": "string",
      "configurable": true,
      "credential": false,
      "value": "dynatrace-org",
      "optional": false
    },
    ".properties.space": {
      "type": "string",
      "configurable": true,
      "credential": false,
      "value": "dynatrace-space",
      "optional": false
    },
    ".properties.apply_open_security_group": {
      "type": "boolean",
      "configurable": true,
      "credential": false,
      "value": false,
      "optional": false
    },
    ".properties.allow_paid_service_plans": {
      "type": "boolean",
      "configurable": true,
      "credential": false,
      "value": false,
      "optional": false
    },
    ".properties.dynatrace_service_plans": {
      "type": "collection",
      "configurable": true,
      "credential": false,
      "value": [
        {
          "guid": {
            "type": "uuid",
            "configurable": false,
            "credential": false,
            "value": "466e9d2b-c387-4039-9211-54933933c6bd",
            "optional": false
          },
          "name": {
            "type": "string",
            "configurable": true,
            "credential": false,
            "value": "someplanname",
            "optional": false
          },
          "environmentid": {
            "type": "string",
            "configurable": true,
            "credential": false,
            "value": "somenvid",
            "optional": false
          },
          "apitoken": {
            "type": "string",
            "configurable": true,
            "credential": false,
            "value": "someapitoken",
            "optional": false
          },
          "apiurl": {
            "type": "string",
            "configurable": true,
            "credential": false,
            "value": null,
            "optional": true
          }
        }
      ],
      "optional": true
    },
    ".properties.appmon_service_plans": {
      "type": "collection",
      "configurable": true,
      "credential": false,
      "value": [
        {
          "guid": {
            "type": "uuid",
            "configurable": false,
            "credential": false,
            "value": "7b9fc69d-a293-408d-a5f5-38b28020f93c",
            "optional": false
          },
          "name": {
            "type": "string",
            "configurable": true,
            "credential": false,
            "value": "eu-west-collector",
            "optional": false
          },
          "description": {
            "type": "string",
            "configurable": true,
            "credential": false,
            "value": "eu-west collector",
            "optional": false
          },
          "collector_host": {
            "type": "string",
            "configurable": true,
            "credential": false,
            "value": "54.154.154.181",
            "optional": false
          },
          "collector_port": {
            "type": "port",
            "configurable": true,
            "credential": false,
            "value": 9998,
            "optional": false
          }
        }
      ],
      "optional": true
    },
    ".properties.dynatrace_broker_enable_global_access_to_plans": {
      "type": "boolean",
      "configurable": true,
      "credential": false,
      "value": true,
      "optional": false
    },
    ".properties.appmon_broker_enable_global_access_to_plans": {
      "type": "boolean",
      "configurable": true,
      "credential": false,
      "value": true,
      "optional": false
    },
    ".deploy-all.vm_credentials": {
      "type": "salted_credentials",
      "configurable": false,
      "credential": true,
      "value": {
        "identity": "vcap",
        "password": "***",
        "salt": "***"
      },
      "optional": false
    },
    ".deploy-all.app_credentials": {
      "type": "salted_credentials",
      "configurable": false,
      "credential": true,
      "value": {
        "password": "***",
        "salt": "***"
      },
      "optional": false
    },
    ".delete-all.vm_credentials": {
      "type": "salted_credentials",
      "configurable": false,
      "credential": true,
      "value": {
        "identity": "vcap",
        "password": "***",
        "salt": "***"
      },
      "optional": false
    },
    ".delete-all.app_credentials": {
      "type": "salted_credentials",
      "configurable": false,
      "credential": true,
      "value": {
        "password": "***",
        "salt": "***"
      },
      "optional": false
    }
  }
}
```