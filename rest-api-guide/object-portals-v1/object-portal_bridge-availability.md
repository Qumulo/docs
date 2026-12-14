---
category: /Object Portals V1
methods:
  get:
    summary: '[preview] Returns which bridges a create may ask for on this cluster:
      OFF where the cluster can''t hold bridges, and otherwise the level its license
      grants. On a Qumulo-managed Azure cluster, a bridge that uses the cluster''s
      own key vault may be created whatever the license grants.'
    parameters: []
    response_body:
      schema: "{\n  \"description\": \"api_object_bridge_availability\",\n  \"type\"\
        : \"object\",\n  \"properties\": {\n    \"level\": {\n      \"type\": \"string\"\
        ,\n      \"enum\": [\n        \"OFF\",\n        \"READ_ONLY\",\n        \"\
        READ_WRITE\"\n      ],\n      \"description\": \"OFF: no bridges. READ_ONLY:\
        \ only READ_ONLY bridges. READ_WRITE: READ_ONLY and READ_WRITE_EXPORT bridges,\
        \ and on AWS FROZEN bridges.:\\n * `OFF` - OBJECT_BRIDGE_LICENSE_OFF,\\n *\
        \ `READ_ONLY` - OBJECT_BRIDGE_LICENSE_READ_ONLY,\\n * `READ_WRITE` - OBJECT_BRIDGE_LICENSE_READ_WRITE\"\
        \n    }\n  }\n}"
    responses:
    - code: '200'
      description: Return value on success
    preview: true
rest_endpoint: /v1/object-portal/bridge-availability
api_version: v1
deprecated: false
permalink: /rest-api-guide/object-portals-v1/object-portal_bridge-availability.html
sidebar: rest_api_guide_sidebar
---
