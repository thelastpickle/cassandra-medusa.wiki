# Testing and Development

Run the integration tests

```
./run_integration_tests.sh
```

To only run a specific scenario in the feature file, use the `-t`/`--tags` flag.

```
cd tests/integration/
behave -t s3
```

This will run only the tests relevant to S3.