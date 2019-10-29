ENVIRONMENT VARIABLE

- Edit file with this path ~/.profile from command line with “vim ~/.profile”
- Add line “export VARIABLE_NAME=value” remember to press i before adding the text 
- Close vim (esc :wq)
- Restart the terminal
- Write the command “echo $VARIABLE_NAME” to see if it loads properly

- To load the variable in js:
- const <variable_name> = process.env.VARIABLE_NAME
- and we print it just once to see if it works:
	console.log(<variable_name>);

Remember to restart the terminal before checking, or else the environment variable won’t be loaded

-Delete the console.log