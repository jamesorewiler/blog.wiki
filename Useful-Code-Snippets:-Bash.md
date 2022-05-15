This is a collection of useful Bash snippets I've come across.

### Get real local account name... not any alias' that may exist

currentuser=`/bin/ls -l /dev/console | /usr/bin/awk '{ print $3 }'`
