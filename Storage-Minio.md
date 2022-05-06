# To set up

### Right after running the docker command, let's access [minio local](http://localhost:9000/).
![Login minio](https://github.com/guizoio/GoCreatePDF/blob/main/stuff/img/login.png)

1. Login screen, log in with the credentials provided in the [docker-compose](https://github.com/guizoio/GoCreatePDF/blob/main/docker-compose.yml) file.
* environment
* * **MINIO_ROOT_USER**
* * **MINIO_ROOT_PASSWORD**

### Let's create the bucket
1. Top right menu, **buckets** option, then **create bucket** button.
![Create Bucket](https://github.com/guizoio/GoCreatePDF/blob/main/stuff/img/create_bucket.png)
![Bucket](https://github.com/guizoio/GoCreatePDF/blob/main/stuff/img/bucket.png)

2. Bucket Name: **pdf**
3. Button **Create Bucket**

### Now let's configure the user
1. Top right menu, **Identity** > **Users**, **Create User** button.
![Create User](https://github.com/guizoio/GoCreatePDF/blob/main/stuff/img/create_user.png)
![User](https://github.com/guizoio/GoCreatePDF/blob/main/stuff/img/user.png)

2. Fill in the agreement, username and password fields.
3. Select all policy fields, _consolAdmin_, _diagnostics_, _readonly_, _readwrite_, _writeonly_.
4. Button **Save**

### Let's configure the user's access key
1. Right after creating the user, access its options by clicking on the user, this screen will open.
![service Account](https://github.com/guizoio/GoCreatePDF/blob/main/stuff/img/service_account.png)
2. Let's click on **Service Accounts**, and then on **Create service account**.
3. When opening the modal let's create in create.
![Token](https://github.com/guizoio/GoCreatePDF/blob/main/stuff/img/token.png)
4. When we get to this screen, let's copy the fields to our [env.example](https://github.com/guizoio/GoCreatePDF/blob/main/.env.example) file.
* env.example
* * **ACCESS_KEY_ID**, will receive the field = **Access Key**
* * **SECRET_ACCESS_KET**, will receive the field = **Secret Key**
5. Then you can close the modal. and it's configured.