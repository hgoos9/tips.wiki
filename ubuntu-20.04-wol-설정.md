# ubuntu 20.04 wol 설정

* netplan yaml 파일에 wakeonlan true만 하면 안되고, mac 기입해줘야 wol 활성화됨.

* sudo ethtool enp1s0 로 wakeonlan g 로 되어 있는것 확인.

https://ubuntuforums.org/showthread.php?t=2394211

https://askubuntu.com/questions/1405533/how-to-automatically-enable-wake-on-lan-for-a-network-interface-on-ubuntu-20-04
