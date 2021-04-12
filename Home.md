# Wiki! 

Here is the official wiki for `mkproj`.

# Usage

1. Install the `mkproj` cli for your system.

2. Configure it to only make a project with tools that you have installed.

> This is needed, since this tool only serves to make projects as a simple one-liner. It does not contain any build tools itself!

3. Make a project:

Example: make a project in the current directory using [Next.JS](https://nextjs.org/).
```bash
mkproj <project-name> -m nextjs
```

This tool make a project directory inside the current working directory named the project name, and uses the specified tool to make it (ex: use [Yarn](https://yarnpkg.com/) instead of [NPM](https://www.npmjs.com/)).

You can run the following if you need help using the CLI:
```bash
mkproj -h
```

You can also make a project in another directory if you would like using the `-ip /path/to/desired/parent/directory` flag-option combo.

`-i` or `--make-in-other` need the `-p` or `--parent-directory` option, since `-i` tells the CLI to ask for a parent directory given by the `-p` option.