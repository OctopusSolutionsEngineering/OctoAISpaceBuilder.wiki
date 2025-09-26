Space Builder:

Base URL: https://spacebuilder-hweqdqezbrd3cbgf.eastus-01.azurewebsites.net/

## Create Plan

* POST /api/terraformplan

Headers:

* X-Octopus-ApiKey - Octopus API key (use this or Authorization)
* Authorization - Octopus bearer token (use this or X-Octopus-ApiKey)
* X-Octopus-Url - Octopus server URL

### Example Body

```json
{
  "data": {
    "type": "terraformplan",
    "attributes": {
      "server": "https://mattc.octopus.app",
      "space_id": "Spaces-282",
      "configuration": "provider \"octopusdeploy\" {\n  space_id = \"${trimspace(var.octopus_space_id)}\"\n}\n\nterraform {\n\n  required_providers {\n    octopusdeploy = { source = \"OctopusDeploy/octopusdeploy\", version = \"1.3.8\" }\n  }\n  required_version = \">= 1.6.0\"\n}\n\nvariable \"octopus_space_id\" {\n  type        = string\n  nullable    = false\n  sensitive   = false\n  description = \"The ID of the Octopus space to populate.\"\n}\n\ndata \"octopusdeploy_project_groups\" \"my_project_group\" {\n  ids          = null\n  partial_name = \"My Project Group\"\n  skip         = 0\n  take         = 1\n}\n\nresource \"octopusdeploy_project_group\" \"my_project_group\" {\n  count = length(data.octopusdeploy_project_groups.my_project_group.project_groups) == 0 ? 1 : 0\n  name = \"My Project Group\"\n}\n"
    }
  }
}
```

### Example Response

```json
{
    "data": {
        "id": "1c0a73ff-a66e-4f6c-8878-1c40631b1c0d",
        "type": "terraformplan",
        "attributes": {
            "configuration": "",
            "created": "2025-09-26T02:30:46.058020135Z",
            "plan": null,
            "plan_text": "\nOpenTofu used the selected providers to generate the following execution\nplan. Resource actions are indicated with the following symbols:\n  + create\n\nOpenTofu will perform the following actions:\n\n  # octopusdeploy_project_group.my_project_group[0] will be created\n  + resource \"octopusdeploy_project_group\" \"my_project_group\" {\n      + id       = (known after apply)\n      + name     = \"My Project Group\"\n      + slug     = (known after apply)\n      + space_id = (known after apply)\n    }\n\nPlan: 1 to add, 0 to change, 0 to destroy.\n",
            "server": "14a8e4ce896d76b12510fd07ff5e3e6c85a747df9af6fbcb0b512ab2fa9099c2",
            "space_id": "Spaces-282"
        }
    }
}
```

## Apply Plan

* POST /api/terraformapply

Headers:

* X-Octopus-ApiKey - Octopus API key (use this or Authorization)
* Authorization - Octopus bearer token (use this or X-Octopus-ApiKey)
* X-Octopus-Url - Octopus server URL

### Example Body

plan_id is the ID returned from the Create Plan step.

```json
{
  "data": {
    "type": "terraformapply",
    "attributes": {
      "server": "https://mattc.octopus.app",
      "space_id": "Spaces-282",
      "plan_id": "1c0a73ff-a66e-4f6c-8878-1c40631b1c0d"
    }
  }
}
```

### Example Response

```json
{
    "data": {
        "id": "8c9816d1-acb0-438c-b798-7a3e2bfc894d",
        "type": "terraformapply",
        "attributes": {
            "apply_text": "octopusdeploy_project_group.my_project_group[0]: Creating...\noctopusdeploy_project_group.my_project_group[0]: Creation complete after 1s [id=ProjectGroups-5568]\n\nApply complete! Resources: 1 added, 0 changed, 0 destroyed.\n",
            "plan_id": "1c0a73ff-a66e-4f6c-8878-1c40631b1c0d",
            "server": "14a8e4ce896d76b12510fd07ff5e3e6c85a747df9af6fbcb0b512ab2fa9099c2"
        }
    }
}
```