# Multipart upload implementation

\> How is multipart file upload implemented for s3?

● The S3 multipart upload implementation in boto3 is built around the s3transfer library with boto3 providing the high-level interface and configuration.

  Key Implementation Points:

  Main files:
  - boto3/s3/transfer.py - S3Transfer class and TransferConfig
  - boto3/s3/inject.py - Injects transfer methods into S3 clients/resources
  - boto3/crt.py - AWS Common Runtime transfer manager

  Automatic multipart decision:
  - Files ≥ 8MB automatically use multipart upload
  - Configurable via TransferConfig(multipart_threshold=8*MB)

  Configuration options:
  TransferConfig(
      multipart_threshold=8*MB,    # When to split into parts
      multipart_chunksize=8*MB,    # Size of each part
      max_concurrency=10,          # Concurrent uploads
      preferred_transfer_client="auto"  # CRT vs classic
  )

  Integration:
  - Methods like upload_file() are injected into S3 clients and resources via inject.py:55-92
  - Uses either classic s3transfer or newer CRT implementation for better performance
  - Handles progress callbacks, retries, and error handling automatically

  The actual multipart logic (CreateMultipartUpload → UploadPart → CompleteMultipartUpload) is handled by the underlying s3transfer library, with boto3 providing the convenient interface and configuration management.

\> Explain exectly how s3transfer works by the HTTP request level, how is upload implemented, especially with the multipart upload requests