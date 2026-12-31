# dotenv-zig

<p align="center">
    <em>A .env file reader for Zig.</em>
</p>

<p align="center">
    <a href="build.zig.zon"><img alt="zig" src="https://img.shields.io/badge/zig-0.17.1%2B-blue.svg?style=flat-square"></a>
    <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
</p>

<p align="center">
    <a href="examples"><strong>Examples</strong></a>
</p>

<br>

dotenv-zig loads environment variables from a `.env` file. The format has no specification, and python-dotenv is used as the reference implementation. The library supports variable interpolation and can override the existing environment. An invalid line is reported with its position, and the remaining lines are loaded.
