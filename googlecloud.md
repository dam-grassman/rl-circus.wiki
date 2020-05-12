# Google Cloud Plateform

### Access a VM associated with your gcloud account

```
gcloud computes instances [start|stop] <vm_name>
gcloud computes ssh <vm_name>
gcloud compute ssh --ssh-flag="-L localhost:8888:<vm_name>:6006" <vm_name> --zone <zone>
```

Remark to choose user : <username@vm_name>

# Use VS Code Remotly on VM

Install code-server
```
export VERSION=`curl -s https://api.github.com/repos/cdr/code-server/releases/latest | grep -oP '"tag_name": "\K(.*)(?=")'

wget https://github.com/cdr/code-server/releases/download/$VERSION/code-server$VERSION-linux-x64.tar.gz

tar -xvzf code-server$VERSION-linux-x64.tar.gz

cd code-server$VERSION-linux-x64
```

Start the server 

```
./code-server --no-auth --port 8080
```

Remember to open a port on your local machine to link it with the one on the VM

```
gcloud compute ssh --ssh-flag="-L localhost:8888:<vm_name>:8080" <vm_name> 
```

# Google Cloud Storage tips

`Cloud Storage permet de stocker des objets non structurés dans des conteneurs appelés "buckets". Vous pouvez diffuser des données statiques directement à partir de Cloud Storage, ou l'utiliser dans le but de stocker des données pour d'autres services de Google Cloud Platform`

### Create a GSC (Google Cloud Storage) bucket

If you don't already have GCS set up, create a new GCS account and set up a new project. Then, use the following commands to create a bucket to host your media and set this new bucket to be publicly-readable.

```
export RL_TEACHER_GCS_BUCKET="gs://yourbucket/"
gsutil mb $RL_TEACHER_GCS_BUCKET
gsutil defacl ch -u AllUsers:R $RL_TEACHER_GCS_BUCKET
```

If you have existing objects in the bucket that you want to make publicly readable, you can run
```
gsutil acl ch -u AllUsers:R gs://yourbucket/**
```

### Google Cloud Engine
