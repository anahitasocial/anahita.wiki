## Before you start

Make sure that your server meets the system requirements:

1. **Linux** or **Unix** server. You may encounter problems on a Windows server.
2. Apache 2.0+ (with mod_mysql, mod_xml, mod_zlib) or nginx
3. MySql 5.0+
4. php 5.2+ with APC
5. If you have Zend Optimizer on your server **disable it**!
6. If you have the suhosin patch installed on your server you might get an error. [Here is how you can fix it](https://www.assembla.com/spaces/nooku-framework/wiki/Known_Issues).
7. Composer package management. You can download it following the instructions on
http://getcomposer.org/ or just run the following command:

    curl -s http://getcomposer.org/installer | php

## Installing Anahita


