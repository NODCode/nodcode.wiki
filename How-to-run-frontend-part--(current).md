All action do in main folder of project (nor in "client" folder)

For commands you maybe will need sudo

1. Install nodejs (use **only** 5.* versions)

	Useful links for installing:

		https://nodejs.org/en/download/
		https://nodejs.org/en/download/package-manager/

	For Linux

		curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
		sudo apt-get install nodejs

	check version after installing, command:

		node --version

2. go to client/src

3. run command (after each pull!!!):

		npm install 

4. open index.html in browser