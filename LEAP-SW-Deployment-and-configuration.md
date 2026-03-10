Getting up and running with LEAP is pretty straight forward. Build an image that can execute on the target platform with nix using:

```
$ git clone https://github.com/t4eq/leap.git
$ cd leap
$ nix build .#leap-target
```

If you are using a release, you don't need to build the image. Releases are pre-built already at https://github.com/T4EQ/leap/releases.

The image is now available at `result/bin/leap-server`. Copy this file to the target computer over SSH and make sure it can bind to network ports below 1024 

```sh
scp ./result/bin/leap-server t4eq@leap.local:~/leap-server
```

Before running the LEAP software, we need a configuration file. A template for this file can be obtained from [here](https://github.com/T4EQ/leap/blob/main/docs/vds_config_template.toml). *Note that this example is not meant to be used blindly, as it is mostly helpful for local development*.

*For deployments, it is suggested to use the following file as a base and adapt as needed:*
```toml
debug = false

[db_config]
runtime_path = "/var/lib/leap/runtime_path"
busy_timeout = "10 seconds"
pool_size = 16

[downloader_config]
concurrent_downloads = 3
content_path = "/var/lib/leap/content_path"
remote_server = "s3://vds-example-bucket" # This must be customized based on the remote server address
update_interval = "5 minutes"

[downloader_config.retry_params]
initial_backoff = "5 seconds"
backoff_factor = 1.5
max_backoff = "2 hours"

[http_config]
listen_address = "0.0.0.0"
listen_port = 80
```

Then, over in the target computer (with `ssh t4eq@leap.local`) prepare to run the software:
```sh
$ sudo rm -r /var/lib/leap/
$ mkdir -p /var/lib/leap/{runtime_path,content_path,config}
$ cat >/var/lib/leap/config/config.toml <<EOF
debug = false

[db_config]
runtime_path = "/var/lib/leap/runtime_path"
busy_timeout = "10 seconds"
pool_size = 16

[downloader_config]
concurrent_downloads = 3
content_path = "/var/lib/leap/content_path"
remote_server = "s3://vds-example-bucket" # This must be customized based on the remote server address
update_interval = "5 minutes"

[downloader_config.retry_params]
initial_backoff = "5 seconds"
backoff_factor = 1.5
max_backoff = "2 hours"

[http_config]
listen_address = "0.0.0.0"
listen_port = 80
EOF
```

Finally execute the VDS software with:

```
$ mkdir -p /var/lib/leap/content_path
$ mkdir -p /var/lib/leap/runtime_path
$ sudo ./leap-server
```

Then, on you host computer, use your browser (Firefox/Chrome) to navigate to `http://leap.local`. You can see LEAP status at `http://leap.local/status`.