# Adding ISO's & Networking

* ISO's web address: http://192.168.3.120:8000 on cyber.local

### Creating a new Datastore

1. First, click New Datastore in the ESXi web interface

![image](https://user-images.githubusercontent.com/70913875/214586782-2f1fd7df-90e4-4052-b72d-f6a3e53f6b99.png)

2. Select the correct partition, and move through the prompts as asked and hit finish when complete and your new datastore should show up.

### Create a directory on a datastore

1. Go to the datastore browser, select your datastore, and hit create directory

![image](https://user-images.githubusercontent.com/70913875/214587564-129290e4-0b52-4c00-b27e-9f95b4277147.png)

### How to enable SSH in ESXi

1. Navigate to the ESXi web interface, and hover over actions, services, then click on **Enable SSH** , shown below

![image](https://user-images.githubusercontent.com/70913875/214587939-dbfc160b-faaa-41b3-8a7f-26e360b800cb.png)

### Adding ISO's to the datastore

1. First, SSH into your box and navigate to the datastore and the ISO's directory we created above.

![image](https://user-images.githubusercontent.com/70913875/214588917-e32b5270-cddd-4068-a5f3-2da7b6a3c6be.png)

2. Copy the link address to the ISO that you want, and paste it into the terminal combining it with a wget like below.

![image](https://user-images.githubusercontent.com/70913875/214589607-ef3a771d-b0a8-4246-b99d-96e7e93c2379.png)

### Adding a new Virtual Switch Port in ESXi

1. Navigate to the networking tab and select add virtual standard switch

![image](https://user-images.githubusercontent.com/70913875/214590471-de5a7e4c-8830-48d8-be3a-82eef7eb2c69.png)

2. Fill out a name and determine what uplinks are necessary, in this case none and click finish.

![image](https://user-images.githubusercontent.com/70913875/214590681-d9594852-246f-4f06-b31f-fec4f0fec413.png)

### Adding a Port Group

1. Navigate to the networking tab, and click **Add a port group** and fill out the correct information, selecting the correct switch to use. When done, hit finish.  

![image](https://user-images.githubusercontent.com/70913875/214591204-35eb1249-6c14-45ba-b55a-81a4805566b8.png)




