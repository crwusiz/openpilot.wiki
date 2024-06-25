# Branch address Description
" Branch name " : " orignal branch address " -> " smiskol installer address "

# AGNOS (C3)

Comma Release3 : https://github.com/commaai/openpilot/tree/release3 -> https://jmtechn.com/c3

Dragonpilot Release3 : https://github.com/dragonpilot-community/dragonpilot/tree/d3 -> https://jmtechn.com/dp_c3

Sunnyhaibin dev-c3 : https://github.com/sunnyhaibin/sunnypilot/tree/dev-c3 -> https://jmtechn.com/sp_c3

neokii C3 (neokii fork) : https://github.com/jmtechn-as/openpilot/tree/hkg_master -> https://jmtechn.com/neokii_c3

carrot C3 : https://github.com/ajouatom/openpilot/tree/carrot-master -> https://jmtechn.com/carrot_c3

crwusiz default branch : https://github.com/crwusiz/openpilot/ ->  https://jmtechn.com/op_cr

bolt c3 : https://github.com/jc01rho-openpilot-BoltEV2019-KoKr/boltpilot/tree/develop -> https://tiny.one/boltpilot-develop ,https://jmtechn.com/bolt_c3

# NEOS (C2)

Comma Release2 : https://github.com/commaai/openpilot/tree/release2 -> https://jmtechn.com/c2

Dragopilot Release2 : https://github.com/dragonpilot-community/dragonpilot/tree/d2 -> https://jmtechn.com/dp_c2

neokii C2 (neokii fork) : https://github.com/jmtechn-as/openpilot/tree/neokii_c2 -> https://jmtechn.com/neokii_c2

crwusiz master0814 : https://github.com/crwusiz/openpilot/tree/master0814_c2 -> https://jmtechn.com/0814_c2

Bolt C2 (ds5ajd) : https://github.com/ds5ajd/openpilot/tree/0814 -> https://jmtechn.com/bolt_c2

Nexo C2 (gomtings fork) : https://github.com/jmtechn-as/openpilot/tree/nexo_c2 -> https://jmtechn.com/nexo_c2

Durango Genesis DH : https://github.com/moncler0578/openpilot/tree/GENESIS -> https://jmtechn.com/dh


***

c2 neossetup ssh

cd /data/data/ai.comma.plus.neossetup

wget https://jmtechn.com/installer (install dp d2)

tmux a (view download progress)

( ` -> d ) ( tmux windows deattach )

reboot

***

c2 openpilot installer script
 -> script.sh <github_username> <repository_name> <branch_name>

#!/usr/bin/bash
rm -fr /data/openpilot ;
cd /data/ &&

git clone https://github.com/$1/$2 -b $3 --single-branch --depth=1 openpilot &&

touch /data/data/com.termux/files/continue.sh &&
echo "#!/usr/bin/bash" >> /data/data/com.termux/files/continue.sh &&
echo "cd /data/openpilot" >> /data/data/com.termux/files/continue.sh &&
echo "exec ./launch_openpilot.sh" >> /data/data/com.termux/files/continue.sh &&

chmod u+x /data/data/com.termux/files/continue.sh &&
reboot

***