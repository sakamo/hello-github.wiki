** MySQLユーザ名の文字数制限　**
[MySQL] MySQLのユーザー名の文字数は16文字まで

16文字以上のユーザ指定をすると次のエラーがでる。
GRANT ALL PRIVILEGES ON abcdefghijklmnopqrst.* TO abcdefghijklmnopqrst@localhost IDENTIFIED BY '*********';
ERROR 1470 (HY000): String 'abcdefghijklmnopqrst' is too long for user name (should be no longer than 16)


http://d.hatena.ne.jp/Loups-garous/20120908/1347131299