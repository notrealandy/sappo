# sappo

Lightweight, Tox-native HTTP framework built on `std:net`.

## Install

```sh
toxc add sappo
```

## Usage

```tox
import std:io
import @libs:sappo

fun home(&req Request) Response
  return sappo:text("Hello from sappo!")
end

fun get_user(&req Request) Response
  let id string = req:param("id")
  return sappo:json("{\"id\":\"|id|\"}")
end

fun auth(&req Request) Response
  if !req:has_header("Authorization") then
    let r Response = sappo:text("Unauthorized")
    return r:status(401)
  end
  return sappo:pass()
end

pub fun main()
  let r Result<int64> = sappo:new()
    :guard(auth)
    :get("/", home)
    :get("/users/:id", get_user)
    :listen("127.0.0.1", 8080)

  if !r.ok then
    io:eprintln(r.err)
  end
end
```

## License

MIT — see [LICENSE](LICENSE).
