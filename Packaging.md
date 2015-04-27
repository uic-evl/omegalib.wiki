> **Last revision:** v6.4 - 26 April 2015

<p align="middle"><img src="https://github.com/uic-evl/omegalib/wiki/Packaging/Installer.png"/ width="600"></p>

The omegalib runtime and modules can be packaged into a binary installer to simplify deployment and automate updates. 
Packaging is currently only supported on windows, with OSX/Linux support planned for version 7.0.

Packaging uses the [[Omegalib Maintenance Utilities|MaintenanceUtils]].

For this guide we assume you are working on  local omegalib install called `master`.
Before packaging a build of omegalib, make sre all your desired modules are installed, and you have built at least once in release
mode. You can make sure you are up to date with your build doing
```
>omega build master
```

Next, prepare your build for packaging:
```
> omega pack.prepare master
```
This command will copy all the installation files in a staging area (the `install` directory inside your omegalib root dir).

You can now generate the installer binaries and repository packages:
```
> omega pack.build master
```
After this command completes, you will have an executable in the install irectory called `OmegalibSetup.exe`. 
This is the executable you will distribute. Note that the size of this file does not depend on which modules 
you are packaging: they will be downloaded by the user when they are selected during the installation
process.

Finally, you can publish your package repository:
```
> omega pack.publish master
```
This will publish the package to S3: the default repository target is s3://omegalib/repository/master. 
The first time you run this command, the maintenance tool will download the AWS command line utilities.
You will need to manually set your public/secret access keys to be able to publish to your S3 bucket.
For more information see http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html

### Publishing to a custom repository ###
To publish a package repository to a custom S3 bucket, do the following:
- Make a copy of cmake/pack.publish (ie. pack.publish.custom)
- Edit pack.publish.custom and change the variable `REPO_S3_URL` to point to your S3 repository url
- Edit `<omega root>/install/config/config-online.xml.in` and set your repository public url in the **RemoteRepositories** section:
```
    <RemoteRepositories>
     <Repository>
             <Url>http://yourbucket.s3.amazonaws.com/your/url</Url>
             <Enabled>1</Enabled>
             <DisplayName>Main repository</DisplayName>
     </Repository>
    </RemoteRepositories>
```
- run `omega pack.prepare`, `omega pack.build` and `omega pack.publish.custom` on your omegalib root.