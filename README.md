# nuni/uuid

Names for things that a program can give by itself, without asking a database, in [nuni](https://github.com/nuni-lang/nuni).

```sh
nuni add github.com/nuni-lang/uuid
```

```nuni
module Main exposing (main)

import Json
import Uuid exposing (Uuid)


type alias Order =
    { id : Uuid, item : String }


main : String
main =
    Json.encode { id = Uuid.ordered (), item = "tea" }
```

It writes `{"id":"01a2c34a-a399-7b80-b418-f4da43760a17","item":"tea"}`, with another `id` each time.

- **`Uuid.ordered ()`** begins with the time, so that new rows go to the end of a database's index and not all over it. It is version 7. It is no reliable
  order: two of the same microsecond may be in any, and clocks differ.
- **`Uuid.random ()`** is nothing but chance, for what must not tell when it was made. It is version 4.

A `Uuid` goes into JSON and into a column `uuid` of PostgreSQL as it is, and comes back as one.

All of it: `nuni doc Uuid`.

## Status

nuni is an alpha version, so both the language and this package may change.

It is under the [MIT licence](LICENSE).
