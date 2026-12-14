---
category: /Audit Log V2
methods:
  get:
    summary: Retrieves the configuration for the specified audit log destination.
    parameters:
    - name: id
      description: The audit log destination ID.
      required: true
    response_body:
      schema: "{\n  \"description\": \"api_audit_destination\",\n  \"type\": \"object\"\
        ,\n  \"properties\": {\n    \"id\": {\n      \"description\": \"id\",\n  \
        \    \"type\": \"string\"\n    },\n    \"config\": {\n      \"description\"\
        : \"config\",\n      \"type\": \"object\",\n      \"properties\": {\n    \
        \    \"type\": {\n          \"type\": \"string\",\n          \"enum\": [\n\
        \            \"SYSLOG\",\n            \"CLOUDWATCH\",\n            \"LOCAL\"\
        \n          ],\n          \"description\": \"type:\\n * `CLOUDWATCH` - AUDIT_DESTINATION_CLOUDWATCH,\\\
        n * `LOCAL` - AUDIT_DESTINATION_LOCAL,\\n * `SYSLOG` - AUDIT_DESTINATION_SYSLOG\"\
        \n        },\n        \"name\": {\n          \"description\": \"name\",\n\
        \          \"type\": \"string\"\n        },\n        \"enabled\": {\n    \
        \      \"description\": \"enabled\",\n          \"type\": \"boolean\"\n  \
        \      },\n        \"server_address\": {\n          \"description\": \"server_address\"\
        ,\n          \"type\": \"string\"\n        },\n        \"server_port\": {\n\
        \          \"description\": \"server_port\",\n          \"type\": \"number\"\
        \n        },\n        \"log_format\": {\n          \"type\": \"string\",\n\
        \          \"enum\": [\n            \"csv\",\n            \"json\"\n     \
        \     ],\n          \"description\": \"log_format:\\n * `csv` - SYSLOG_AUDIT_FORMAT_CSV,\\\
        n * `json` - SYSLOG_AUDIT_FORMAT_JSON\"\n        },\n        \"log_group_name\"\
        : {\n          \"description\": \"log_group_name\",\n          \"type\": \"\
        string\"\n        },\n        \"region\": {\n          \"description\": \"\
        region\",\n          \"type\": \"string\"\n        },\n        \"excluded_categories\"\
        : {\n          \"type\": \"array\",\n          \"items\": {\n            \"\
        type\": \"string\",\n            \"enum\": [\n              \"FILE_DATA_READ\"\
        ,\n              \"FILE_DATA_WRITE\",\n              \"FILE_METADATA_READ\"\
        ,\n              \"FILE_METADATA_WRITE\",\n              \"ADMINISTRATIVE\"\
        \n            ],\n            \"description\": \"The audit categories to exclude\
        \ from this destination. You can't exclude every audit category.:\\n * `ADMINISTRATIVE`\
        \ - AUDIT_CATEGORY_ADMINISTRATIVE,\\n * `FILE_DATA_READ` - AUDIT_CATEGORY_FILE_DATA_READ,\\\
        n * `FILE_DATA_WRITE` - AUDIT_CATEGORY_FILE_DATA_WRITE,\\n * `FILE_METADATA_READ`\
        \ - AUDIT_CATEGORY_FILE_METADATA_READ,\\n * `FILE_METADATA_WRITE` - AUDIT_CATEGORY_FILE_METADATA_WRITE\"\
        \n          }\n        }\n      }\n    }\n  }\n}"
    responses:
    - code: '200'
      description: Return value on success
    preview: false
  put:
    summary: Replaces the configuration for the specified audit log destination.
    parameters:
    - name: id
      description: The audit log destination ID.
      required: true
    - name: If-Match
      description: ETag for expected version
      required: false
    response_body:
      schema: "{\n  \"description\": \"api_audit_destination\",\n  \"type\": \"object\"\
        ,\n  \"properties\": {\n    \"id\": {\n      \"description\": \"id\",\n  \
        \    \"type\": \"string\"\n    },\n    \"config\": {\n      \"description\"\
        : \"config\",\n      \"type\": \"object\",\n      \"properties\": {\n    \
        \    \"type\": {\n          \"type\": \"string\",\n          \"enum\": [\n\
        \            \"SYSLOG\",\n            \"CLOUDWATCH\",\n            \"LOCAL\"\
        \n          ],\n          \"description\": \"type:\\n * `CLOUDWATCH` - AUDIT_DESTINATION_CLOUDWATCH,\\\
        n * `LOCAL` - AUDIT_DESTINATION_LOCAL,\\n * `SYSLOG` - AUDIT_DESTINATION_SYSLOG\"\
        \n        },\n        \"name\": {\n          \"description\": \"name\",\n\
        \          \"type\": \"string\"\n        },\n        \"enabled\": {\n    \
        \      \"description\": \"enabled\",\n          \"type\": \"boolean\"\n  \
        \      },\n        \"server_address\": {\n          \"description\": \"server_address\"\
        ,\n          \"type\": \"string\"\n        },\n        \"server_port\": {\n\
        \          \"description\": \"server_port\",\n          \"type\": \"number\"\
        \n        },\n        \"log_format\": {\n          \"type\": \"string\",\n\
        \          \"enum\": [\n            \"csv\",\n            \"json\"\n     \
        \     ],\n          \"description\": \"log_format:\\n * `csv` - SYSLOG_AUDIT_FORMAT_CSV,\\\
        n * `json` - SYSLOG_AUDIT_FORMAT_JSON\"\n        },\n        \"log_group_name\"\
        : {\n          \"description\": \"log_group_name\",\n          \"type\": \"\
        string\"\n        },\n        \"region\": {\n          \"description\": \"\
        region\",\n          \"type\": \"string\"\n        },\n        \"excluded_categories\"\
        : {\n          \"type\": \"array\",\n          \"items\": {\n            \"\
        type\": \"string\",\n            \"enum\": [\n              \"FILE_DATA_READ\"\
        ,\n              \"FILE_DATA_WRITE\",\n              \"FILE_METADATA_READ\"\
        ,\n              \"FILE_METADATA_WRITE\",\n              \"ADMINISTRATIVE\"\
        \n            ],\n            \"description\": \"The audit categories to exclude\
        \ from this destination. You can't exclude every audit category.:\\n * `ADMINISTRATIVE`\
        \ - AUDIT_CATEGORY_ADMINISTRATIVE,\\n * `FILE_DATA_READ` - AUDIT_CATEGORY_FILE_DATA_READ,\\\
        n * `FILE_DATA_WRITE` - AUDIT_CATEGORY_FILE_DATA_WRITE,\\n * `FILE_METADATA_READ`\
        \ - AUDIT_CATEGORY_FILE_METADATA_READ,\\n * `FILE_METADATA_WRITE` - AUDIT_CATEGORY_FILE_METADATA_WRITE\"\
        \n          }\n        }\n      }\n    }\n  }\n}"
    responses:
    - code: '200'
      description: Return value on success
    preview: false
    request_body:
      schema: "{\n  \"description\": \"api_audit_destination_config\",\n  \"type\"\
        : \"object\",\n  \"properties\": {\n    \"type\": {\n      \"type\": \"string\"\
        ,\n      \"enum\": [\n        \"SYSLOG\",\n        \"CLOUDWATCH\",\n     \
        \   \"LOCAL\"\n      ],\n      \"description\": \"type:\\n * `CLOUDWATCH`\
        \ - AUDIT_DESTINATION_CLOUDWATCH,\\n * `LOCAL` - AUDIT_DESTINATION_LOCAL,\\\
        n * `SYSLOG` - AUDIT_DESTINATION_SYSLOG\"\n    },\n    \"name\": {\n     \
        \ \"description\": \"name\",\n      \"type\": \"string\"\n    },\n    \"enabled\"\
        : {\n      \"description\": \"enabled\",\n      \"type\": \"boolean\"\n  \
        \  },\n    \"server_address\": {\n      \"description\": \"server_address\"\
        ,\n      \"type\": \"string\"\n    },\n    \"server_port\": {\n      \"description\"\
        : \"server_port\",\n      \"type\": \"number\"\n    },\n    \"log_format\"\
        : {\n      \"type\": \"string\",\n      \"enum\": [\n        \"csv\",\n  \
        \      \"json\"\n      ],\n      \"description\": \"log_format:\\n * `csv`\
        \ - SYSLOG_AUDIT_FORMAT_CSV,\\n * `json` - SYSLOG_AUDIT_FORMAT_JSON\"\n  \
        \  },\n    \"log_group_name\": {\n      \"description\": \"log_group_name\"\
        ,\n      \"type\": \"string\"\n    },\n    \"region\": {\n      \"description\"\
        : \"region\",\n      \"type\": \"string\"\n    },\n    \"excluded_categories\"\
        : {\n      \"type\": \"array\",\n      \"items\": {\n        \"type\": \"\
        string\",\n        \"enum\": [\n          \"FILE_DATA_READ\",\n          \"\
        FILE_DATA_WRITE\",\n          \"FILE_METADATA_READ\",\n          \"FILE_METADATA_WRITE\"\
        ,\n          \"ADMINISTRATIVE\"\n        ],\n        \"description\": \"The\
        \ audit categories to exclude from this destination. You can't exclude every\
        \ audit category.:\\n * `ADMINISTRATIVE` - AUDIT_CATEGORY_ADMINISTRATIVE,\\\
        n * `FILE_DATA_READ` - AUDIT_CATEGORY_FILE_DATA_READ,\\n * `FILE_DATA_WRITE`\
        \ - AUDIT_CATEGORY_FILE_DATA_WRITE,\\n * `FILE_METADATA_READ` - AUDIT_CATEGORY_FILE_METADATA_READ,\\\
        n * `FILE_METADATA_WRITE` - AUDIT_CATEGORY_FILE_METADATA_WRITE\"\n      }\n\
        \    }\n  }\n}"
  patch:
    summary: Modifies the configuration for the specified audit log destination.
    parameters:
    - name: id
      description: The audit log destination ID.
      required: true
    - name: If-Match
      description: ETag for expected version
      required: false
    response_body:
      schema: "{\n  \"description\": \"api_audit_destination\",\n  \"type\": \"object\"\
        ,\n  \"properties\": {\n    \"id\": {\n      \"description\": \"id\",\n  \
        \    \"type\": \"string\"\n    },\n    \"config\": {\n      \"description\"\
        : \"config\",\n      \"type\": \"object\",\n      \"properties\": {\n    \
        \    \"type\": {\n          \"type\": \"string\",\n          \"enum\": [\n\
        \            \"SYSLOG\",\n            \"CLOUDWATCH\",\n            \"LOCAL\"\
        \n          ],\n          \"description\": \"type:\\n * `CLOUDWATCH` - AUDIT_DESTINATION_CLOUDWATCH,\\\
        n * `LOCAL` - AUDIT_DESTINATION_LOCAL,\\n * `SYSLOG` - AUDIT_DESTINATION_SYSLOG\"\
        \n        },\n        \"name\": {\n          \"description\": \"name\",\n\
        \          \"type\": \"string\"\n        },\n        \"enabled\": {\n    \
        \      \"description\": \"enabled\",\n          \"type\": \"boolean\"\n  \
        \      },\n        \"server_address\": {\n          \"description\": \"server_address\"\
        ,\n          \"type\": \"string\"\n        },\n        \"server_port\": {\n\
        \          \"description\": \"server_port\",\n          \"type\": \"number\"\
        \n        },\n        \"log_format\": {\n          \"type\": \"string\",\n\
        \          \"enum\": [\n            \"csv\",\n            \"json\"\n     \
        \     ],\n          \"description\": \"log_format:\\n * `csv` - SYSLOG_AUDIT_FORMAT_CSV,\\\
        n * `json` - SYSLOG_AUDIT_FORMAT_JSON\"\n        },\n        \"log_group_name\"\
        : {\n          \"description\": \"log_group_name\",\n          \"type\": \"\
        string\"\n        },\n        \"region\": {\n          \"description\": \"\
        region\",\n          \"type\": \"string\"\n        },\n        \"excluded_categories\"\
        : {\n          \"type\": \"array\",\n          \"items\": {\n            \"\
        type\": \"string\",\n            \"enum\": [\n              \"FILE_DATA_READ\"\
        ,\n              \"FILE_DATA_WRITE\",\n              \"FILE_METADATA_READ\"\
        ,\n              \"FILE_METADATA_WRITE\",\n              \"ADMINISTRATIVE\"\
        \n            ],\n            \"description\": \"The audit categories to exclude\
        \ from this destination. You can't exclude every audit category.:\\n * `ADMINISTRATIVE`\
        \ - AUDIT_CATEGORY_ADMINISTRATIVE,\\n * `FILE_DATA_READ` - AUDIT_CATEGORY_FILE_DATA_READ,\\\
        n * `FILE_DATA_WRITE` - AUDIT_CATEGORY_FILE_DATA_WRITE,\\n * `FILE_METADATA_READ`\
        \ - AUDIT_CATEGORY_FILE_METADATA_READ,\\n * `FILE_METADATA_WRITE` - AUDIT_CATEGORY_FILE_METADATA_WRITE\"\
        \n          }\n        }\n      }\n    }\n  }\n}"
    responses:
    - code: '200'
      description: Return value on success
    preview: false
    request_body:
      schema: "{\n  \"description\": \"api_audit_destination_config_delta\",\n  \"\
        type\": \"object\",\n  \"properties\": {\n    \"type\": {\n      \"type\"\
        : \"string\",\n      \"enum\": [\n        \"SYSLOG\",\n        \"CLOUDWATCH\"\
        ,\n        \"LOCAL\"\n      ],\n      \"description\": \"type:\\n * `CLOUDWATCH`\
        \ - AUDIT_DESTINATION_CLOUDWATCH,\\n * `LOCAL` - AUDIT_DESTINATION_LOCAL,\\\
        n * `SYSLOG` - AUDIT_DESTINATION_SYSLOG\"\n    },\n    \"name\": {\n     \
        \ \"description\": \"name\",\n      \"type\": \"string\"\n    },\n    \"enabled\"\
        : {\n      \"description\": \"enabled\",\n      \"type\": \"boolean\"\n  \
        \  },\n    \"server_address\": {\n      \"description\": \"server_address\"\
        ,\n      \"type\": \"string\"\n    },\n    \"server_port\": {\n      \"description\"\
        : \"server_port\",\n      \"type\": \"number\"\n    },\n    \"log_format\"\
        : {\n      \"type\": \"string\",\n      \"enum\": [\n        \"csv\",\n  \
        \      \"json\"\n      ],\n      \"description\": \"log_format:\\n * `csv`\
        \ - SYSLOG_AUDIT_FORMAT_CSV,\\n * `json` - SYSLOG_AUDIT_FORMAT_JSON\"\n  \
        \  },\n    \"log_group_name\": {\n      \"description\": \"log_group_name\"\
        ,\n      \"type\": \"string\"\n    },\n    \"region\": {\n      \"description\"\
        : \"region\",\n      \"type\": \"string\"\n    },\n    \"excluded_categories\"\
        : {\n      \"type\": \"array\",\n      \"items\": {\n        \"type\": \"\
        string\",\n        \"enum\": [\n          \"FILE_DATA_READ\",\n          \"\
        FILE_DATA_WRITE\",\n          \"FILE_METADATA_READ\",\n          \"FILE_METADATA_WRITE\"\
        ,\n          \"ADMINISTRATIVE\"\n        ],\n        \"description\": \"The\
        \ audit categories to exclude from this destination. You can't exclude every\
        \ audit category.:\\n * `ADMINISTRATIVE` - AUDIT_CATEGORY_ADMINISTRATIVE,\\\
        n * `FILE_DATA_READ` - AUDIT_CATEGORY_FILE_DATA_READ,\\n * `FILE_DATA_WRITE`\
        \ - AUDIT_CATEGORY_FILE_DATA_WRITE,\\n * `FILE_METADATA_READ` - AUDIT_CATEGORY_FILE_METADATA_READ,\\\
        n * `FILE_METADATA_WRITE` - AUDIT_CATEGORY_FILE_METADATA_WRITE\"\n      }\n\
        \    }\n  }\n}"
  delete:
    summary: Deletes the specified audit log destination.
    parameters:
    - name: id
      description: The audit log destination ID.
      required: true
    - name: If-Match
      description: ETag for expected version
      required: false
    response_body: {}
    responses:
    - code: '200'
      description: Return value on success
    preview: false
rest_endpoint: /v2/audit/destinations/{id}
api_version: v2
deprecated: false
permalink: /rest-api-guide/audit-log-v2/v2_audit_destinations_id.html
sidebar: rest_api_guide_sidebar
---
