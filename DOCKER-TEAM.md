![image](https://user-images.githubusercontent.com/97912341/231797102-e638904e-7f59-42c4-82f7-78d34d3a5615.png)

**Install docker:**

- `sudo apt update`
- `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
- `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
- `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
- `apt-cache policy docker-ce`
- `sudo apt install docker-ce`
- `sudo systemctl status docker`


**Install docker-compose:**

- `sudo curl -L "[https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname](https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
- `sudo chmod +x /usr/local/bin/docker-compose`
- `docker-compose --version`

***

**What is Mongo?**

- It's an open-source, NoSQL document-oriented database that's scalable and flexible. It's ideal for managing large volumes of unconstructed data. It's used in modern web applications, where data is constantly being generated and needs to be quickly access and analyzed. It's available on a variety of different platforms like Windows, Linux, and macOS.

**Installing MongoDB:**

- create a new text file by typing the command: "sudo nano docker-compose.yml" and insert what the image has below. Make sure you indent correctly, or else it will not work.

![image](https://user-images.githubusercontent.com/97912341/231802228-f5f646ac-8f5e-4bb4-8885-674a5025ed64.png)

After saving that, the next command you want to run is `docker compose up -d` and what this does is start the defined containers in a docker compose file.

Then to make sure the state of your containers are 'Up', run `docker-compose ps`. If your containers aren't up, research the code or status and figure out why.

Then open a web browser and navigate over to 'http://yourip:port' and complete set up.

![image](https://user-images.githubusercontent.com/97912341/231803063-8c2491a5-14fd-4225-8fdb-5c54c9e0fe50.png)


