# ddREST

A REST implementation of the DoorDash Consumer MCP server.

The [README](https://github.com/LarveyOfficial/ddREST#readme) covers installing
and running it. Everything else lives here.

## Pages

| Page | What is in it |
| --- | --- |
| **[Logging in](Logging-in)** | The paste-back OAuth flow, step by step, and why it works that way. |
| **[Device pairing](Device-pairing)** | RFC 8628-style pairing for a TV, a headless box, or anything awkward to paste URLs into. |
| **[Sessions](Sessions)** | Silent renewal, how long a session lives, what is stored and what protects it, and the lifetime settings. |
| **[Endpoints](Endpoints)** | Every route, the tool behind it, locations, optional parameters, errors, and response shapes. |
| **[Development](Development)** | Running the tests and a map of the source. |

## Where things are

- **Just want it running?** README → *Quick start*, *Docker* or *Unraid*.
- **Logging in for the first time?** [Logging in](Logging-in).
- **Signing in a device with no browser?** [Device pairing](Device-pairing).
- **Wondering why you are being asked to log in again?** [Sessions](Sessions).
- **Looking for a parameter?** [Endpoints](Endpoints), or the live Swagger UI
  your instance serves at `/docs`.

`/docs` is generated from the running instance's own route definitions, so it is
always accurate for the version you are on. These pages explain the *why*; the
`/docs` page is the reference.

## Disclaimer

**ddREST is not affiliated with, endorsed by, or supported by DoorDash**, and
access to the MCP server is gated by DoorDash's own allowlist. See the
[README](https://github.com/LarveyOfficial/ddREST#disclaimer) for the full
statement — it applies to everything documented here.
