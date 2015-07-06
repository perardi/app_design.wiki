https://icons8.com/2015/06/24/unofficial-style-guide-to-windows10icons/

find -f . png | while read line; do pngcrush -ow -rem allb -brute -reduce -res 96 $line; done