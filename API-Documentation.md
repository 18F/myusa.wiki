# What software generates the API documentation.

The API documentation is currently being generated using the feat/markdown branch of the petrbela fork of the rspec_api_blueprint gem to generate the blueprint markdown and Aglio to render the markdown into a HTML file.

# Where to include documentation

API doc generation requires modification to the controller and rpsec files as explained in the next section.

# How to generate documetation

To generate the API doc, each API rspec test needs to start with a "describe Group 'ControllerClass'" with each individual test starting with a "describe GET/POST/PUT 'url'". Additional information for each test is included in the controller by starting the comment group with the "describe url" of the rspec test.

After the controller and rspec files are modified, the rspec tests are run. This will generate blueprint .md files in the api_docs folder. The content of the various .md files are combined into a single .md file along with explanatory intro text. This file should be placed in the /public/developer folder. Aglio is then run in the terminal to generate the DOC .html file. The Anglio command line to process the api.md file looks like the following:
 
aglio -i public/developer/api.md -o public/developer/api.html

The following is an example from the code for the Profile API.

In the spec test file is:

```ruby
  describe "Group Profile" do
    before do
       @token = build_access_token(@app)
    end
    describe "GET /api/profile?schema=" do
      it "Get the user profile with limited attributes, schema true" do
        response = get "/api/profile", {"schema" => "true"}, {'HTTP_AUTHORIZATION' => "Bearer #{@token}"}
        expect(response.status).to eq 200
      end
    end
    describe "GET /api/profile" do
      it "Get the user profile with all attributes" do
         response = get "/api/profile", nil, {'HTTP_AUTHORIZATION' => "Bearer #{@token}"}
         expect(response.status).to eq 200
      end
    end
  end
```


In the controller is:

```ruby
  #GET /api/profile?schema=
  #
  #Get the user profile with attributes limited to just those chosen by app owner during app registration in schema format.
  #
  # + Parameters
  #
  #  + schema (required, boolean, `true`)
  
  #GET /api/profile
  #
  #Get the user profile with attributes limited to just those chosen by app owner during app registration.
```


These additions to the controller and rspec file produce the following markdown file after running the rspec test:

```ruby
# Group Profile


## GET /api/profile?schema=

Get the user profile with attributes limited to just those chosen by app owner during app registration in schema format.

+ Parameters

 + schema (required, boolean, `true`)

+ Response 200 (application/json; charset=utf-8)

    {
      "email": "joe@citizen.org",
      "givenName": "Joe",
      "additionalName": null,
      "familyName": "Citizen",
      "homeLocation": {
        "streetAddress": "",
        "addressLocality": null,
        "addressRegion": null,
        "postalCode": null
      },
      "telephone": null,
      "gender": null
    }

## GET /api/profile

Get the user profile with attributes limited to just those chosen by app owner during app registration.

+ Response 200 (application/json; charset=utf-8)

    {
      "title": null,
      "first_name": "Joe",
      "middle_name": null,
      "last_name": "Citizen",
      "suffix": null,
      "address": null,
      "address2": null,
      "city": null,
      "state": null,
      "zip": null,
      "gender": null,
      "marital_status": null,
      "is_parent": null,
      "is_student": null,
      "is_veteran": null,
      "is_retired": "0",
      "email": "joe@citizen.org",
      "phone_number": null,
      "mobile_number": null,
      "uid": "4c108bd5-2042-421b-b09f-4a004dbd441d",
      "id": "4c108bd5-2042-421b-b09f-4a004dbd441d"
    }
```

The rendered markdown looks like this:

![](https://github.com/18F/myusa-server/blob/devel/public/profile_api_html_screenshot.png)