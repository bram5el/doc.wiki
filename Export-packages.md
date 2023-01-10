### Get all dpkg pack | grep package with install option | delete install coloumn
    dpkg --get-selections | grep  -G "\sinstall" | awk '{print$1}' > installedpackages

### Install packages
    apt update
    cat installedpackages | xargs sudo aptitude install
