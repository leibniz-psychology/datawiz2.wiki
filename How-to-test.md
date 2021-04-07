# Test strategy

DataWiz is done by a small team and therefore we lack a proper requirement engineer.
All tests done are therefore not the state of the art of quality management.
We appreciate any help in improving our quality management.

The tests you find for DataWiz are mostly regression tests.
This mean everything we tested just verified one intention of it working.
Most tests should be simple enough to rewrite, if the intention of a functionality changes.

You will find the traditional test categories for DataWiz.
This means unit, integration and functional tests:

- Unit tests are only for our own logic and completely isolited classes.
- Integration tests are for services and their cooperation with their dependencies.
- Functional tests simulate real browser traffic and will break easily, so therefore we have less of them.
 
# Known Issues

If you decide to install `psalm/plugin-phpunit` you will face unexpected errors.
Your tests will fail because of missing methods and there is not much you can do about it.
We didn't found the time to completely investigate on the problem but if you have a solution, please open an issue.