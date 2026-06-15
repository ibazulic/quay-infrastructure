The scripts here provide an easy way to deploy Quay using either `podman` or `docker` compose. The scripts provided are **AS IS** and should not be used in a production environment.

## Installation instructions
Make sure you have `docker/podman compose` installed. For RHEL users, the `podman compose` command is not natively available, but you can follow [this guide](https://www.redhat.com/en/blog/install-epel-linux) to set it up and install it.
The envinronment that the componse file uses is defined in the `quay-infrastructure.env` file. While not all values are mandatory, I would highly recommend setting up your own passwords for the database and for the Garage S3 service. TLS termination is done on `Haproxy` which requires a certificate bundle with the private key. I will assume a rootful installation. Please also note that this guide uses official Red Hat images for Quay and PostgreSQL. For community images, you'll need to change the `quay-infrastructure.yaml` file.

1. Log into `registry.redhat.io`.
2. Create the necessary directories:

   ~~~
   # mkdir -pv /opt/quay/{config,garage,haproxy,postgresql}
   # mkdir -pv /opt/quay/garage/{data,meta}
   ~~~

   Set proper permissions on all the directories:

   ~~~
   # setfacl -m user:1001:rwx /opt/quay/config
   # chown 26:26 /opt/quay/postgresql
   ~~~

3. Clone the git repository into the `/opt/quay` directory:

   ~~~
   # cd /opt/quay && git clone https://github.com/ibazulic/quay-infrastructure.git .
   ~~~

4. Edit the `quay-infrastructure.env` file and set up your defaults. Make sure that all required values (will be marked) are filled.
5. Edit the Garage S3 toml file `/opt/quay/garage/garage.toml` and make the appropriate changes. For more information what needs to be changed, please visit the [official documentation](https://garagehq.deuxfleurs.fr/documentation/quick-start/).
6. Copy the `bundle.pem` containing your Quay certificate(s) and private key into `/opt/quay/haproxy/bundle.pem`.
7. Start the deployment by running:

   ~~~
   # podman compose -f quay-infrastructure.yaml --env quay-infrastructure.env up -d
   ~~~

After a minute or two, Quay should be available on the provided hostname. You can verify that Quay is running properly by issuing:

~~~
# curl -kv https://localhost/health/instance
~~~

on the node where Quay is deployed. All container logs are stored in system journal, if anything goes wrong, you can check them there.
