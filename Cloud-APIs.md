##APIs
### greenworks.saveTextFoFile(file_path, file_content, success_callback, [error_callback])

* `file_path` String
* `file_content` String
* `success_callback` Function()
* `error_callback` Function(err)

### greenworks.readTextFromFile(file_path, success_callback, [error_callback])

* `file_path` String
* `success_callback` Function(file_content)
  * `file_content` String: represents the content of `file_name` file.
* `error_callback` Function(err)

### greenworks.saveFilesToCloud(files_path, success_callback, [error_callback])

* `files_path` Array of String 
* `success_callback` Function()
* `error_callback` Function(err)

Writes mutilple local files to Steam Cloud. 

### greenworks.isCloudEnabled()

Returns a `Boolean` indicates whether cloud is enabled for the current app.

### greenworks.enableCloud(flag)

* `flag` Boolean

Enables/Disables the cloud feature for the current app.

### greenworks.getCloudQuota(success_callback, [error_callback])

* `success_callback` Function(total_bytes, available_bytes)
  * `total_bytes` Integer: total bytes of quota
  * `available_bytes` Integer: available bytes of quota
* `error_callback` Function(err)
