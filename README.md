# OpenVPN_OpenSSL_XOR_GOST

<b>Collection of patches (Linux,Windows,Android) for OpenVPN (xor-patched) and OpenSSL with working gost-engine</b>

If anyone wants to test:

I'm attaching the patch version from Claude.ai + compiled versions of openvpn-2.6.23 (Linux and Windows only) & kmod-ovpn-dco (only for Linux kernel < 6.16!!! - more details here: https://github.com/OpenVPN/ovpn-dco)

DCO patches and driver for Linux:

https://github.com/user-attachments/files/31514445/lib.modules.updates.drivers.net.ovpn-dco.zip

https://github.com/user-attachments/files/31514444/dco-xor-files.zip

xor-patched OpenVPN version 2.6.23 for Linux (dco-enabled):
https://github.com/funchaser/OpenVPN_OpenSSL_XOR_GOST/releases/download/collection_3/openvpn-2.6.23.zip

xor-patched OpenVPN version 2.6.23 for Windows (dco-enabled):
https://github.com/funchaser/OpenVPN_OpenSSL_XOR_GOST/releases/download/collection_3/openvpn-2.6.23-mingw.zip

A small bonus for those who need it - openssl v3.6.5 for Linux & Windows GOST patched & enabled; instructions, sample client and server configs, sample log.

https://github.com/funchaser/OpenVPN_OpenSSL_XOR_GOST/releases/download/collection_3/openssl-3.6.5.zip

https://github.com/funchaser/OpenVPN_OpenSSL_XOR_GOST/releases/download/collection_3/openssl-3.6.5-mingw.zip

Xor-patched OpenVPN version 2.6.23 for Android (GOST - patched & enabled):
https://github.com/funchaser/OpenVPN_OpenSSL_XOR_GOST/releases/download/collection_3/main-ui-ovpn23-universal-release.apk

To check GOST, you can use the configs from the examples, but add the following line to the client: <b>providers default legacy gostprov</b>


Если у кого-то есть желание протестировать:

Прикрепляю версию патчей от Claude.ai + откомпилированные версии openvpn-2.6.23 (linux and windows only) & kmod-ovpn-dco
( only for Linux kernel < 6.16 !!! - подробнее здесь: https://github.com/OpenVPN/ovpn-dco )
    
DCO патчи и драйвер для linux

xor-patched OpenVPN версия 2.6.23 для linux (dco-enabled):

xor-patched OpenVPN версия 2.6.23 для windows (dco-enabled):

маленький бонус для тех, кому надо - openssl v 3.6.5 для linux & windows GOST patched & enabled; инструкция, пример конфигов клиента и сервера, образец лога.

xor-patched OpenVPN версия 2.6.23 для Android (GOST - patched & enabled)

для проверки ГОСТ можно использовать конфиги из примеров, только добавить в клиенте строчку: <b>providers default legacy gostprov</b>
