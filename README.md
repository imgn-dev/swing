# swing

swing is a framework for desktop applications in Swing, on Java 25, in development. The [vision](docs/vision.md) describes its principles, features and roadmap. The [API documentation](https://imgn.dev/swing/api/snapshot/) of the main branch is published on every push to it.

## Building

Prerequisites:

- A JDK 25 or later.

The parent, `be.imgn.parent:parent:2027-01-SNAPSHOT`, and the imgn libraries, gaia 0.3.0-SNAPSHOT, inject 0.2.2-SNAPSHOT and toml 0.3.0-SNAPSHOT, are snapshots: install each of them locally first (`./mvnw install` in its repository).

Then:

```bash
./mvnw install
```

`scripts/javadoc.sh . target/apidocs` builds the API documentation of every module as one site, with the JDK 25 `javadoc` on the path.

The acceptance ports of milestone 1, in `swing-examples`, run with `java -p <module path> -m be.imgn.swing.examples/<class>`, for example `be.imgn.swing.examples.addressbook.AddressBookApp`.

## License

[Apache License 2.0](LICENSE).
