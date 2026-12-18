# CreateApplicationRequestDatabase

Optional database configuration. class rds-instance (default): an RDS instance sized by instanceClass, storageGb, multiAz. class aurora-serverless: one Aurora Serverless v2 cluster shared by all the application\'s environments; it scales from 0 ACU (pauses after 300 s idle) to maxAcu, and instanceClass, storageGb and multiAz do not apply. The first connection after a pause takes some seconds: the app must retry it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**_class** | **string** | The database class. | [optional] [default to ClassEnum_RdsInstance]
**maxAcu** | **number** | aurora-serverless only: the capacity ceiling in ACUs, in steps of 0.5. | [optional] [default to 4]
**engine** | **string** | Database engine type (MySQL 8.4, Postgres) | [optional] [default to EngineEnum_Mysql]
**instanceClass** | **string** | Database instance class. Burstable db.t4g.micro to db.t4g.2xlarge, or dedicated-CPU db.m7g.large, db.m7g.xlarge, db.m7g.2xlarge. | [optional] [default to 'db.t4g.micro']
**storageGb** | **number** | Allocated storage in GiB. Storage autoscaling is on, up to 1000. | [optional] [default to 20]
**multiAz** | **boolean** | Enable Multi-AZ deployment (higher availability and cost) | [optional] [default to false]

## Example

```typescript
import { CreateApplicationRequestDatabase } from '@quantcdn/quant-client';

const instance: CreateApplicationRequestDatabase = {
    _class,
    maxAcu,
    engine,
    instanceClass,
    storageGb,
    multiAz,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
