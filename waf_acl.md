[[waf]]

> web access firewall access control list. Controls what traffic to forward to the protected resource (e.g. [[alb]] or [[cloudfront]] distribution)

A list of ips/http headers/locations/query params/query rate to allow/deny.

- cannot associate with an s3 bucket policy. It gets linked to an alb, cloudfront dist etc.