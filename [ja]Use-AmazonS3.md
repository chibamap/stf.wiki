# Set up

## AWS profile

Put credential file under "$HOME/.aws/credentials". This feature uses "stf-storage" profile by default.
```
[stf-storage]
aws_access_key_id = {your access key}
aws_secret_access_key = {your secret key}
```
See [[http://docs.aws.amazon.com/AWSJavaScriptSDK/guide/node-configuring.html]] for more information.

## File expiration

Set　file expiration on AWS management console for economy.

See [[https://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html]] for more information.



# Run

## Run with Minimum arguments
specify storage type to launch options

```
stf local --storage-type s3 --storage-options '["--bucket", "{your-bucket-name}"]'
```

Replace {your-bucket-name} with your amazon s3 Bucket name.


## Specify endpoint

This feature uses Tokyo region endpoint by default. Put endpoint specification if you want to use other.

```
stf local --storage-type s3 --storage-options '["--bucket", "{your-bucket-name}", "--endpoint", "ENDPOINT"]'
```

Replace ENDPOINT with endpoint that you want to use.

e.g.
```
stf local --storage-type s3 --storage-options '["--bucket", "{your-bucket-name}", "--endpoint", "s3-us-west-2.amazonaws.com"]'
```

See [[https://docs.aws.amazon.com/general/latest/gr/rande.html#s3_region]] for more information.


## Use other profile

```
stf local --storage-type s3 --storage-options '["--bucket", "{your-bucket-name}", "--profile", "YOUR_PROFILENAME"]'
```

replace YOUR_PROFILENAME with your profile name that you want to use.

e.g.
```
stf local --storage-type s3 --storage-options '["--bucket", "{your-bucket-name}", "--profile", "default"]'
```
