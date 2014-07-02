# What software generates the API documentation.

The API documentation is currently being generated using the feat/markdown branch of the petrbela fork of the rspec_api_blueprint gem to generate the blueprint markdown and Aglio to render the markdown into a HTML file.

# Where to include documentation

API doc generation requires modification to the controller and rpsec files as explained in the next section.

# How to generate documetation

To generate the API doc each API rspec test needs to start with a describe "Group 'ControllerClass'" with each individual test starting with a describe "GET/POST/PUT 'url'". Additional information for each test is included in the controller by starting the comment group with the url describe of the test.

After the controller and rspec files are modified, the rspec tests are run. This will generate blueprint .md files in the api_docs folder. The content of the various .md files should be combined into a single .md file along with explanatory intro text. This file should be placed in a folder in /public such as developer. Aglio is then run in the terminal to generate the DOC .html file. A typical Anglio command line could look like the following:
 
aglio -i public/developer/api.md -o public/developer/api.html

The following is an example from the code for the Profile API.

In the spec test file is:



In the controller is:

`  #GET /api/profile?schema=
  #
  #Get the user profile with attributes limited to just those chosen by app owner during app registration in schema format.
  #
  # + Parameters
  #
  #  + schema (required, boolean, `true`)
  
  #GET /api/profile
  #
  #Get the user profile with attributes limited to just those chosen by app owner during app registration.`

These additions to the controller and rspec file produce the following 