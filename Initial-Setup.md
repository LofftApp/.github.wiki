This is the initial setup of both the mobile Application and the Core API of Lofft. It is a mirror of what is located on Notion. 

## The Basics

Currently the lofft git repository has two core apps that are required for the development of the lofft applications. To get set up both these apps will need to be cloned onto your home computer. 

Before starting create a folder Lofft within your code folder or similar. The `-p` in this command will create the code directory if has not yet been created. 

```bash
$ mkdir -p ~/code/lofft
```

## Lofft Mobile App

### Downloading & Setup

The lofft mobile app is located in the following [[repository](https://github.com/LofftApp/lofftMobileApp)](https://github.com/LofftApp/lofftMobileApp), ensure that you have been added to the development team on GitHub to be able to clone it to your computer. To clone the repo to your computer run the following commands:

```bash
# ~/code/lofft

$ gh repo clone LofftApp/lofftMobileApp
```

Once the app has been downloaded, install the packages using `yarn`

```bash
$ yarn install
```

Once the yarn packages have been installed, then we need to install the CocoaPods if Cocoa pods have not been installed then install cocoa pods. 

```bash
$ gem install cocoapods
```

Install the cocoapods

```bash
# ~/code/lofftApp

$ cd ios && pod install && cd ..
```

Once the pods have been installed then continue to run the app and ensure that it works:

### Secrets & Environment

You should have access to the Hashicorp account through your personal email, if don’t please ask @James or @Adam Tomczyk to be added to it. 

The secrets are required for running the application and must go into a `.env` file in your app home directory. 

Copy and past the follwing into the ENV file for the **Mobile App**

```bash
LOFFT_API_CLIENT_SECRET=hWLH9uCfAS9021LZD8KxSJUWg9JJddqf-lu8
LOFFT_API_CLIENT_ID=OLVbnt6KnftLBrtOfASDFGASDFNOER
MAPBOX_API_KEY=sk.ey...
```

`LOFFT_API_CLIENT_SECRET` and `LOFFT_API_CLIENT_ID`

This is accessed after adding the `rails core` application, from the database once it has been seeded. They are located within the `oauth_applications` table.

![Screenshot 2024-05-16 at 18.02.17.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/040af58d-b52e-46d1-a077-6455bc0b5be6/2956c373-7191-4525-84a3-6ab2307fa0d4/Screenshot_2024-05-16_at_18.02.17.png)

`MAPBOX_API_KEY`

This is accessed through the Hasicorp app. 

**`.netrc`**

The final section that needs adding is a `.netrc` file, this may already be created for you, and should only be updated if this is the case. To access it run the following command:

`code ~/.netrc`

Once it opens add the following underneath any other credentials that have been saved within it. 

```bash
machine api.mapbox.com
 login mapbox
 password sk.ey...
```

### Run the application

Before starting the application for the first time, open xCode and install required support files, this will be emulators and any other xCode support software that is required. 

```bash
# ~/code/lofftApp

# iOS emulator
$ yarn ios --simulator iPhone\ 15\ Pro

# Android Emulator
$ yarn android start

---

# iOS Device
# Unable unless you have a developer account. 

# Android Device

$ adb devices # <-- Gets the device ID

$ yarn android --deviceId [deviceID]
```

<aside>
🚨 The Android install currently has layout bugs that will affect development.

</aside>

## Lofft Rails App & API

<aside>
⚠️ Currently the Rails app only acts as an API

</aside>

The Lofft rails application acts as both the web application and an API to allow for the access of data from the database and logic that is required for running the application. 

### Downloading & Setup

```bash
# ~/code/lofft

$ gh repo clone LofftApp/lofft-core
```

Once the app has been cloned to the laptop run the following to install the javascript and ruby packages. 

```bash
# ~/code/lofft-core

$ bundle install

$ yarn install
```

This will run bundler and yarn, installing the required packages. 

### ENV file and Credentials

Now add the env file to the home folder, once this has been created the cloudinary credentials are required. If you don’t have the Lofft credentials person ones can be used and added to the ENV file. 

```bash
CLOUDINARY_URL=cloudinary://...@lofft
```

### Database

The database has all the required core data within a Seed file, this is required to run the application, to install the seed data run the following commands to create, migrate and seed the lofft database. There is no public nor customer information within the seed.  

```bash
# ~/code/lofft-core

$ rails db:create 

$ rails db:migrate

$ rails db:seed
```

Once the seed file has been made within the database there should be two pieces of information that are required to connect the mobile app to the rails application. Use a standard GUI editor to easily access this information. 

### Access the Lofft development Database

For a free GUI editor use dbeaver, this provides a good database to access the data in a table structure. To set up the dbeaver connection click on the plug icon in the top right of the page

![Screenshot 2023-05-10 at 18.57.56.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ec17e823-fabb-499d-828e-010144776eff/Screenshot_2023-05-10_at_18.57.56.png)

Once on this screen, select PostgreSQL to set up the database connection. The required details are:

- Host: [[localhost](http://localhost/)](http://localhost) or 127.0.0.1
- Port: 5432
- Database Name: lofft_core_development
- Username: This is the system user name, check the name in your root directory and this should be the same name for the user.
- Password: This optional and should be blank unless a password was created when the initial postgresql database was created.

![Screenshot 2023-05-10 at 19.00.37.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3e4f007a-2bca-423e-8729-2769eea330c3/Screenshot_2023-05-10_at_19.00.37.png)

### Adding connection data to the Mobile App

The data that is access needs to be save within the mobile apps `.env` file, this will allow for connection to the database and backend services. 

The data is stored within the `oauth_applications` table an iOS client and Android client will exist, you only need to select one and take the `token` and `secret` and save these within the `.env` file of the mobile app. 

```bash
# ~/code/lofft/lofftMobileApp/.env

LOFFT_API_CLIENT_SECRET=qZr5DlPSEWMAKaT0iLZh0pKfnYAdPgQmW_8a0YrA
LOFFT_API_CLIENT_ID=C30NscrfuY16k-D5ZW_Q6znAANs_jfnU2xJqkSI0
```

The codes above are just examples, please ensure to replace these codes with your own. 

<aside>
⚠️ Every time a fresh seed or db creation is made then the data will need to be updated

</aside>

<aside>
🚨 When the .env file is updated, this may not be reflected in the cache and a connection error may occur giving a 400, 404 or 407 error. To fix this run:

`yarn start --reset-cache`

</aside>

### Run the application

The rails application runs with `importmaps` and only required that it is run with the rails server. To start the rails application run:

```bash
$ rails s
```

This will run on `http://localhost:3000` going to this url can test the connection.