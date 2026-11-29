---
title: "dnsdist-yamlify: Convert dnsdist Lua Configurations to YAML"
summary: "A small tool to help migrate dnsdist configurations from Lua to YAML, with hybrid output for configurations that still need Lua."
date: 2026-11-29T00:00:00+01:00
draft: false
tags: ['powerdns', 'dnsdist', 'yaml', 'lua']
pin: false
---

# dnsdist-yamlify: Convert dnsdist Lua Configurations to YAML

I built **dnsdist-yamlify** to make it easier to migrate existing dnsdist Lua configurations to YAML.

The source code is available on [GitHub](https://github.com/dmachard/dnsdist-yamlify), and you can try the [online converter](https://dmachard.github.io/dnsdist-yamlify/), which runs entirely in your browser.

## How it works

The tool parses Lua into an abstract syntax tree and uses metadata extracted from PowerDNS's official YAML definitions to convert supported configuration. It also preserves comments from the original file.

Some configurations rely on custom Lua helpers or dynamic constructs that cannot be represented directly in YAML. For those cases, dnsdist-yamlify can generate a hybrid configuration: a `dnsdist.yml` file alongside a companion `dnsdist.lua`, which dnsdist 2.x loads automatically.

Before converting, the `check` subcommand reports which parts of a configuration are compatible with YAML.

