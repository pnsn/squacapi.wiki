The following steps generate the client python library:

1. First run `docker run -v ${PWD}:/local --rm swaggerapi/swagger-codegen-cli generate -i https://squacapi.pnsn.org/swagger.json -l python  -o /local/.codegen/py `
2. Then rename `swagger_client/api/_api.py` to `swagger_client/api/default_api.py`.
3. Then go into `swagger_client/configuration.py` and change `self.host` to use `https` instead of `http`