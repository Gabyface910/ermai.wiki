If you haven't installed it yet, here's how! It's a really easy setup process (unlike version 2.0.4) that lets you get ErmAI in **ONE SIMPLE COMMAND!**

## Installing ErmAI
Let's spice things up! The __BRAND-NEW__, __ULTRA__ way to get ErmAI is out!
```
pip install ermai
```
That's right, ErmAI is now on PyPI!
Now enjoy your experience! Before you get started, read [how to use ErmAI](https://github.com/Gabyface910/ermai/wiki/Examples-of-Using-ErmAI)

### Info for Linux users
If you have used `pip` before, you might have encountered an error that looks somewhat like this:
```
username@yourcomputer:~ $ pip install [PACKAGE]
error: externally-managed-environment

This environment is externally managed

To install Python packages system-wide, try apt install
python3-xyz, where xyz is the package you are trying to
install.

If you wish to install a non-Debian-packaged Python package,
create a virtual environment using python3 -m venv path/to/venv.
Then use path/to/venv/bin/python and path/to/venv/bin/pip. Make
sure you have python3-full installed.

For more information visit http://rptl.io/venv

note: If you believe this is a mistake, please contact your Python installation or OS distribution provider. You can override this, at the risk of breaking your Python installation or OS, by passing --break-system-packages.
hint: See PEP 668 for the detailed specification.
```
To fix this error, run this:
```
python3 -m venv venv
source venv/bin/activate
```
Now you should see your `$` prompt like this: `(venv) username@yourcomputer:~ $`.
Try running `pip install ermai`. It should work now!