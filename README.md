# TheCorgiPAM
Not using aiobastion lol


pacli_change_password.bat  reads a CSV, and added a sample accounts.csv showing the format. Run it like this:

pacli_change_password.bat "C:\path\accounts.csv"

CSV format: the first line is a header and gets skipped.

SafeName,UserName,Address
WIN_PROD,svc_backup,srv01.corp.local
LINUX_DEV,root,10.1.2.3
