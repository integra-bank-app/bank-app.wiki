## OpenAPI Generator
* generates *clients*, servers, and documentation from OpenAPI 2.0/3.x documents

### Prerequisites:
To generate the frontend API client successfully:
1. Start the backend locally: this ensures the OpenAPI spec can be accessed.
2. Confirm that `http://localhost:8080/v3/api-docs` returns a valid JSON document.

## How to Generate API Client

1. Ensure openapi-generator-cli is installed 
`npm install -g @openapitools/openapi-generator-cli`

2. Run in IntelliJ:
   * Open Run -> Edit Configurations… -> npm -> Add new run configuration

      Configuration details:
      * package.json `\bank-app\frontend\package.json`; 
      * command `run`; 
      * scripts `api:generate`
   * Select Generate API Client run config or via CLI: `npm run api:generate`
3. The generated client will appear in src/api.


***
Code is automatically generated only when running the command. 

! Generated code may overwrite previous code → don’t edit files in src/api manually.

If backend OpenAPI spec changes, rerun the command and commit the updated files.