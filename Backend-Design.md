# Enabling PDP for broker

- The PDP apis are added to the broker (refer the implementation in this folder): https://github.kyndryl.net/bridge-iaiops/broker/tree/main/controller/authorization

- PDP must be enabled in the broker catalog:

```
  "metadata": {
    "depends": [],
    "imageUrl": "data:image/png;base64,",
    "mcmp_authorization": {
      "auth_type": "iamtoken",
      "base_host_url": true,
      "broker_own_pdp": true,
      "pdp_callback_url": "/iaiops-broker/api/authorization/v1",
      "supported_baseroles": [
        "krn:v1:mcmp:public:core-lite:iam:::role:viewer",
        "krn:v1:mcmp:public:core-lite:iam:::role:administrator",
        "krn:v1:mcmp:public:core-lite:iam:::role:editor",
        "krn:v1:mcmp:public:core-lite:iam:::role:operator"
      ]
    }
  }
}
```

# Working of PDP apis

## Creation of access group / policy / users 

- PDP exposes APis for CRUD of access groups, and CRUD of policies

- When a user is added to tenant, that user is synchronized to all brokers enabled on that tenant via SCIM api
  - This happens irrespective of whether user is added to access group / has policy - all created users that accept the invite are synced to broker

- When a user is deleted from tenant, that user is synchronized to all brokers enabled on that tenant via SCIM api
  - This happens irrespective of access group / policy association of user - all deleted users that accept the invite are synced to broker

- When an access group is created on tenant, it is synchronized to all brokers enabled on that tenant via PUT /api/authorization/v1/accessgroups/{accessGroupID}

- When a user is added to an access group, the access group is updated via PUT /api/authorization/v1/tenants/{tenantId}/accessgroups/{accessGroupID}
  - SCIM api is NOT called in this case

- When a policy is added to user, the policy is upserted via PUT /api/authorization/v1/tenants/{tenantId}/policies/{policyID}
  - SCIM api is not called in this case

- When a policy is added to access group, the policy is upserted via PUT /api/authorization/v1/tenants/{tenantId}/policies/{policyID}
  - Access group upsert api is not called
  - No SCIM apis are called

# Removal of users

- When a user is deleted from tenant:
  - SCIM api is called to delete the user. This happens irrespective of access group / policy association of user 
  - If user belongs to any access groups, PUT /api/authorization/v1/tenants/{tenantId}/accessgroups/{accessGroupID} is called for each access group
  - If user has any policy assigned to them, DELETE /api/authorization/v1/tenants/{tenantId}/policies/{policyID} is called for the policies
