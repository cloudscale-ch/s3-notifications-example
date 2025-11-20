# S3 Notification Example

The object storage we offer at cloudscale.ch is based on Ceph and it supports notifications with HTTP/S, Kafka, and AMQP.

See Ceph documentation:
- https://docs.ceph.com/en/latest/radosgw/notifications/
- https://docs.ceph.com/en/latest/radosgw/s3-notification-compatibility/

This gist demonstrates the feature with a minimal Python script that can be run using [`uv`](https://docs.astral.sh/uv/).

With `uv` at the ready, store `notification.py` locally, then run as follows:

```bash
# Configure your credentials
export S3_ENDPOINT="objects.lpg.cloudscale.ch"
export S3_ACCESS_KEY="..."
export S3_SECRET_KEY="..."

# ⚠️ The bucket may not exist yet and is deleted at the end of the script!
export S3_BUCKET="$(uuidgen)"

# Run the script
./notifications --push-endpoint <http/https-url>
```

If you do not have an HTTP/S endpoint at the ready, you can trivially create a test-endpoint by using a launching a Debian 13 instance on our cloud, and run the following on it:

```bash
sudo apt install -y podman
sudo podman run --rm -it -p 80:8080 docker.io/mendhak/http-https-echo
```

As you run the script above, with the public IP of your instance, you should see the logged webhook requests.
