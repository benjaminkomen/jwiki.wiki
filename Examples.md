## ACTIONS
### Login
`// Logs in to the Wikia (you must have an account for this to work).`

`wiki.login("<YOUR_USERNAME>", "<YOUR_PASSWORD>")`
### Edit
`// Test edits Project:Sandbox.`

`wiki.edit("Project:Sandbox", "Some test text", "Edit Summary");`
### Upload a file
`// Uploads a file.  You need to have an autoconfirmed/confirmed account and be logged in.`

`wiki.upload(Paths.get("<PATH_TO_YOUR_TEST_FILE>"), "<TITLE_TO_UPLOAD_FILE_TO>", "This is a test", "test summary");`
## QUERIES
### Get Page Text
`// Gets the text of the main page and prints it.`
`System.out.println( wiki.getPageText("Main Page") );`