###greenworks.Utils.move(source_dir, target_dir)

* `source_dir` String
* `target_dir` String

Moves `source_dir` to `target_dir`.

###greenworks.Utils.createArchive(zip_file_path, source_dir, success_callback, [error_callback])

* `zip_file_path` String
* `source_dir` String
* `success_callback` Function()
* `error_callback` Function(err)

Creates a zip archive of `source_dir`.

###greenworks.Utils.extractArchive(zip_file_path, extract_dir, success_callback, [error_callback])

* `zip_file_path` String
* `extract_dir` String
* `success_callback` Function()
* `error_callback` Function(err)

Extracts the `zip_file_path` to the specified `extract_dir`.
