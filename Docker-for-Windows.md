# Docker for Windows installation guide

## Requirement

- Uninstall Docker Toolbox.
- Windows Pro, Enterprise. Windows Home cannot be able to use this because it does not support Hyper-V.

## Download

Download from [https://hub.docker.com/editions/community/docker-ce-desktop-windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows)

![1](https://user-images.githubusercontent.com/28696888/55367951-baeabc80-5519-11e9-8adf-15e10e507410.png)


## Install

After installation, search for Docker Desktop for Windows then start as Administrator

![2](https://user-images.githubusercontent.com/28696888/55367960-c76f1500-5519-11e9-953a-3cb0bbfc3af2.png)

The Docker Desktop for Windows will ask for Hyper-V, if it is not enable, open **Windows Features** to enable it

![3](https://user-images.githubusercontent.com/28696888/55367962-c8a04200-5519-11e9-8cc6-b7d9da7a6bc3.png)

Then have to restart the computer to apply change, after that, open the Docker Desktop for Windows again as Administrator.

## Start Docker Desktop for Windows

First time open will prompt a login to the Docker Hub, login with your account or register one.

![4](https://user-images.githubusercontent.com/28696888/55367964-c938d880-5519-11e9-8cea-e4a49d5b4745.png)

After that, open CMD, PowerShell or CMDer as Administrator and run **docker ps** to see check the status of docker machine.

If there are any problem, try restarting the Docker Desktop for Windows first then retrying.

![5](https://user-images.githubusercontent.com/28696888/55367991-deae0280-5519-11e9-879c-32976cc331b8.png)

## Start the Application

### Start the docker-compose script:
  * Run this script ```sh dev.sh up```

### Encounter shared volumes issue

  ![6](https://user-images.githubusercontent.com/28696888/55367993-dfdf2f80-5519-11e9-93ff-f3ccfa89e1d1.png)

#### Open Hyper-V Administration Properties

  ![7](https://user-images.githubusercontent.com/28696888/55367995-e1105c80-5519-11e9-8cf7-fd4aea53a4cb.png)

  * Add the **Administrator** user and **Authenticated User**

#### Open **Docker Desktop for Windows** setting

  ![8](https://user-images.githubusercontent.com/28696888/55367998-e2da2000-5519-11e9-949b-5e5914578357.png)

  * Enable driver where the project directory located (for example: **C**) then click Apply.

#### Also make sure that the docker-users group has the **Full Control** access to the project

![image](https://user-images.githubusercontent.com/28696888/55457912-9a079180-5615-11e9-971b-1a1be8b5ac4a.png)

### After that, everything should be ready. Enjoy a very fast development compare to the Docker Toolbox solution. Happy coding.

## Known issues

### Missing CA certificate

  This issue happens when I forgot to uninstall Docker Toolbox in the first place.

  &quot;could not read CA certificate &quot;C:\\Users\\...\\.docker\\machine\\machines\\default\\ca.pem&quot;: open C:\Users\...\.docker\machine\machines\default\ca.pem: The system cannot find the path specified.&quot;

  [https://github.com/docker/for-win/issues/1746](https://github.com/docker/for-win/issues/1746)

### Hyper-V group users

  I had already mentioned about this above.

  [https://github.com/docker/for-win/issues/2946#issuecomment-467295071](https://github.com/docker/for-win/issues/2946#issuecomment-467295071)

### Unauthorized: incorrect username or password

  docker login --username xxx --password yyy

### Docker won't start containers
  
  Turn off fast startup
  [https://github.com/docker/for-win/issues/1038#issuecomment-458440399](https://github.com/docker/for-win/issues/1038#issuecomment-458440399)