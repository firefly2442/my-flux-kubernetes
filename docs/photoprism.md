# Photoprism

Photoprism is a photo management application.

## SSO Using Authentik

Under Authentik, make sure under Providers that the "Signing Key" is
set to the "authentik Self-signed Certificate".  Otherwise, you
may get a looping issue and an inability to login via OIDC.

## Login

Login is handled through Authentik and OpenID Connect.
After logging in and creating the account, the account may
need to be added as an admin.  This can be done by shelling
into the deployed Photoprism container in Kubernetes.

```shell
photoprism users ls
photoprism users mod --role admin akadmin
photoprism users mod --superadmin akadmin
photoprism users ls
```

## Setup

For the initial setup, I copied the original files over from my existing install.
I shelled into the Kubernetes deployed Photoprism container.  I then copied
the files over.

```shell
apt update
apt-get install openssh-client
rsync -avzP carlsonp@192.168.1.226:/home/carlsonp/src/photoprism/originals /photoprism/originals
```

Then check the folder and move files around if needed.

Then go into the Library page and do a complete re-scan of the index.  This will not move
or delete any of the existing files but re-index them and add them to the database.

## Usage

The photo review feature is turned on, this helps to flag blurry photos.  Go into Search -> Review to
check the photos and approve or delete.

To delete photos, archive them first, then go into the archive page and delete them.

## Backups

Every so often, manually take a backup synchronization of the original photos.  Shell into the
Kubernetes deployed Photoprism container.

```shell
apt update
apt-get install openssh-client
rsync -avzP --delete /photoprism/originals/ carlsonp@192.168.1.114:/data/photosbackup/
```

## Debugging

To show the existing secret details which include the OIDC client and secret

```shell
kubectl get secret photoprism-oauth-oidc-secret -n photoprism -o go-template='{{range $k,$v := .data}}{{printf "%s: " $k}}{{base64decode $v}}{{"\n"}}{{end}}'
```

## Links

* [https://www.photoprism.app/](https://www.photoprism.app/)
* [https://truecharts.org/charts/stable/photoprism/](https://truecharts.org/charts/stable/photoprism/)
