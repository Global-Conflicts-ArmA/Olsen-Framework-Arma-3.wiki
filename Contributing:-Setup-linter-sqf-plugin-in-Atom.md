The [linter-sqf](https://atom.io/packages/linter-sqf) plugin is a useful tool to improve the quality of your SQF code and helps to avoid bugs. However, setting it up in [Atom](https://atom.io/) has proven to be a bit confusing. This is a guide to help you get it working.

## Steps:
1. [Download and install Python 3.x+](https://www.python.org/downloads/)
2. Ensure that your Python install directory, root scripts and local scripts directories are on your PATH:
![Environment variables](https://i.ibb.co/5WGkJHR/env-1.png)
3. Open up command prompt and use `pip` to install the sqflint package: `pip install sqflint`
4. Set your `PYTHONPATH` environment variable to your local scripts directory:
![PYTHONPATH](https://i.ibb.co/1mGtPdp/env-2.png)
5. Install the `linter-sqf` package in [Atom](https://atom.io/) and open its settings
6. Set the "Executable Path" to where pip installed the sqflint.exe file:
![Settings](https://i.ibb.co/TbQsXXY/settings.png)

