[[_concept]]

|**Service**|**Primary Purpose**|**How it works**|
|---|---|---|
|**CloudFront**|**Distributing** data (Read-heavy)|Caches files at the Edge. Best for many users downloading the same data.|
|**Global Accelerator**|**Network Path** optimization|Provides static IPs for non-HTTP apps. **Rarely** used specifically for S3.|
|**S3 Transfer Acceleration**|**Uploading** data (Write-heavy)|Uses AWS Edge Locations to "bridge" your data onto the AWS backbone for faster uploads to a bucket.|
