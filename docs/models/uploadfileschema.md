# UploadFileSchema


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        | Example                                                            |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `file_name`                                                        | *str*                                                              | :heavy_check_mark:                                                 | File name                                                          | document.pdf                                                       |
| `content_type`                                                     | *str*                                                              | :heavy_check_mark:                                                 | Content type                                                       | application/pdf                                                    |
| `file_size`                                                        | *float*                                                            | :heavy_check_mark:                                                 | File size in bytes. The maximum is 200 MB (5 MB on the Free plan). | 1024                                                               |