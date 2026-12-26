I have tested the price and discount rules in `DigitalProductTest`, the public methods of `ProductService` in `ProductServiceTest`, and saving, finding and deleting in `InMemoryProductRepositoryTest`.

The repository is mocked in `ProductServiceTest`, so if one of these tests fails, it is not the repository, but rather the service logic.

The coverage report indicates that 100% of the lines in `ProductService` were covered, but most endpoints in `ProductController` are still not tested (33% of lines), and neither is the 20% discount cap in `PhysicalProduct`.