## npm install

If you run into errors while running `npm install` involving `node-gyp` and incompatible python versions, run `npm install --python=python2.7`

## mysql

If you are upgrading an older version of `mysql` and you run into "[ERROR] Column count of mysql.user is wrong", try running `mysql_upgrade -uroot -p` ([more information](https://stackoverflow.com/questions/43846950/column-count-of-mysql-user-is-wrong-expected-42-found-44-the-table-is-probabl))