*********************test***********************
audit server:
public app components main

boosatrap




git@gitlab.com:kellydeli/pops.git


Type

Must be one of the following:

feat: A new feature
fix: A bug fix
docs: Documentation only changes
style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
refactor: A code change that neither fixes a bug nor adds a feature
perf: A code change that improves performance
test: Adding missing or correcting existing tests
chore: Changes to the build process or auxiliary tools and libraries such as documentation generation


git status
$ git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
$ git commit -am "fix(Survey):  Put FSM in copy of the montly penalty email"

git config --global user.email "bjf@xxx.com"
git config -- global user.name "xxx"
sudo apt install rng-tools

gpg --help
gpg --gen-key

git push origin develop




git stash
git flow init -d
git flow feature start AUD-48/empty-page

git stash pop


$ git commit -am "fix(Survey):  Put FSM in copy of the montly penalty email"
git flow feature publish






db.getCollection('surveyResults').find({
_id:ObjectId('987f48e690d4f65c93fb9873')    
});



db.getCollection('surveyResults').update({
_id:ObjectId('987f48e690d4f65c93fb9873')    
},{
    $set:{
        status:'pending'
        }
    })





kiosk-intranet  安装注意node版本 nodejs <= 6.x

 bento.kellydeli.net

node -v
nvm ls-remote
nvm use v6.10.0
nvm install v6.10.0
 rm -rf node_modules
node -v
yarn
npm install



********************************cmd1
```
$ history
    1  ls
    2  node -v
    3  nvm
    4  curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash
    5  vi ~/.extra
    6  exit
    7  nvm
    8  node -v
    9  vi ~/.extra 
   10  vscode-insider-update 
   11  code-insiders .
   12  cd packages/pops-broker/
   13  docker-compose up -d
   14  sudo gpasswd -a $SUDO_USER docker
   15  groupadd docker
   16  gpasswd -a $SUDO_USER docker
   17  whoami
   18  gpasswd -a bingjie docker
   19  sudo gpasswd -a bingjie docker
   20  docker-compose up
   21  docker
   22  sudo systemctl restart docker
   23  docker-compose up
   24  sudo systemctl status docker
   25  sudo docker-compose up
   26  docker ps
   27  sudo reboot
   28  ls
   29  node -v
   30  which node
   31  nvm
   32  nvm install node
   33  node -v
   34  ls
   35  git status
   36  git flow feature start POPS-391/apply-amin-length
   37  git checkout develop 
   38  git branch -d feature/POPS-391/apply-amin-length
   39  git fetch -p
   40  cat /etc/mongod.conf 
   41  vi ~/.extra 
   42  cat ~/.ssh/id_rsa.pub
   43  xclip -sel clip < ~/.ssh/id_rsa.pub
   44  ls
   45  cd workspace/
   46  ls
   47  git clone git@gitlab.com:kellydeli/pops.git
   48  ls
   49  cd pops/
   50  ls
   51  git flow init -d
   52  cd ::
   53  cd ..
   54  ls
   55  git clone https://github.com/mathiasbynens/dotfiles
   56  cd dotfiles/
   57  ls
   58  ./bootstrap.sh 
   59  ls
   60  cd ..
   61  ls
   62  cd pops/
   63  ls
   64  docker ps
   65  ls
   66  git clone git@gitlab.com:kellydeli/audit-app.git
   67  cd audit-app/
   68  code-insiders .
   69  ll
   70  cd pops-kiosk
   71  la
   72  npm run build:dev
   73  npm run dev
   74  docker
   75  docker ps
   76  cd workspace/pops/packages/pops-broker/
   77  docker-compose up
   78  cd ../../
   79  code-insiders ,
   80  code-insiders .
   81  cd ../
   82  *
   83  ll
   84  la
   85  cd
   86  la
   87  cd workspace/
   88  la
   89  cd pops/
   90  la
   91  cd packages/
   92  la
   93  cd pops-backoffice/
   94  cd ..
   95  la
   96  cd pops-backoffice/
   97  npm run dev
   98  npm run build:dev
   99  npm run dev
  100  docker ps
  101  cd pops-kiosk-app/
  102  ll
  103  npm run server:dev
  104  npm run build:dev
  105  npm run dev
  106  npm run server:dev
  107  ll
  108  cd ../../
  109  ls
  110  cd ..
  111  ssh -p 2244 kdadmin@94.23.109.100
  112  scp -P 2244 kdadmin@94.23.109.100:~/dump/auditmanager.tar.gz .
  113  tar xvzf auditmanager.tar.gz 
  114  ll
  115  pwd
  116  cd
  117  cd workspace/
  118  ll
  119  cd pops/
  120  ll
  121  cd packages/
  122  ll
  123  la
  124  cd pops-kiosk-app/
  125  npm run serve:dev
  126  vi package.json 
  127  npm run server:dev
  128  mongo
  129  ll
  130  cd ..
  131  ll
  132  touch printer_mock.sh
  133  subl printer_mock.sh 
  134  chmod +x printer_mock.sh 
  135  ll
  136  la
  137  ./printer_mock.sh 
  138  gulp watch
  139  ll
  140  lq
  141  ll
  142  la
  143  cd ..
  144  cd ../..
  145  la
  146  ll
  147  la
  148  git clone git@gitlab.com:kellydeli/audit-server.git
  149  la
  150  cd audit-server/
  151  la
  152  yarn dev
  153  ll
  154  ls -l
  155  npm install
  156  yarn dev
  157  sudo apt-get install graphicsmagick
  158  sudo apt-get install wkhtmltopdf
  159  yarn dev
  160  npm run build:dev
  161  vi package.json 
  162  npm run build:dev
  163  sudo npm -g install gulp apidoc bower
  164  yarn
  165  git submodule init && git submodule update --remote
  166  bower install
  167  yarn dev
  168  yarn build:dev
  169  yarn dev
  170  gulp watch
  171  cd ..
  172  ls
  173  cd audit-app/
  174  ls
  175  webpack -d --progress --colors --target node-webkit
  176  yarn dev
  177  yarn
  178  yarn dev
  179  npm install gulp -g
  180  yarn
  181  yarn dev
  182  git submodule init
  183  git submodule update --remote
  184  yarn dev
  185  ls
  186  yarn dev
  187  ls
  188  cd workspace/
  189  ls
  190  cd pops
  191  ls
  192  cd ..
  193  ls
  194  cd audit-server/
  195  ls
  196  yarn dev
  197  gulp watch
  198  apt install fctix
  199  sudo apt install fctix
  200  fcitx reload
  201  sudo fcitx reload
  202  ls
  203  cd workspace/
  204  ls
  205  mkdir testBJ
  206  ls
  207  cd testBJ/
  208  git clone https://github.com/babajuer/heroNG2.git heroNG2
  209  ls
  210  cd heroNG2/
  211  ls
  212  npm start
  213  npm install
  214  npm start
  215  ls
  216  npm run build:dev
  217  npm run dev
  218  npm run build:dll:dev
  219  npm run build:app:watch
  220  ls
  221  cd packages/
  222  ls
  223  cd pops-kiosk
  224  npm run build:dev
  225  npm run dev
  226  npm run build:dev
  227  npm run bootstrap
  228  yarn dev
  229  git pull
  230  yarn dev
  231  git status
  232  yarn run commit
  233  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  234  git config --global user.email "bingjie.fang@kellydeli.com"
  235  git config --global user.name "Bingjie FANG"
  236  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  237  sudo apt install rng-tools
  238  gpg --help
  239  gpg --gen-key6
  240  gpg --gen-key
  241  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  242  git status
  243  git push origin develop 
  244  yarn dev
  245  git flow feature start AUD-48/empty-page
  246  git flow init -d
  247  git stash
  248  git flow init -d
  249  git flow feature start AUD-48/empty-page
  250  git stash pop
  251  git statusl
  252  git status
  253  yarn dev
  254  sudo apt-get install graphicsmagick wkhtmltopdf
  255  sudo apt autoremove
  256  sudo apt-get update
  257  sudo apt-get install -y --no-install-recommends     linux-image-extra-$(uname -r)     linux-image-extra-virtual
  258  sudo apt-get install -y --no-install-recommends     apt-transport-https     ca-certificates     curl     software-properties-common
  259  sudo add-apt-repository        "deb https://apt.dockerproject.org/repo/ \
  260         ubuntu-$(lsb_release -cs) \
  261         main"
  262  sudo apt-get update
  263  sudo apt remove docker.io
  264  sudo apt autoclean
  265  sudo apt-get -y install docker-engine
  266  sudo apt-get install graphicsmagick wkhtmltopdf
  267  sudo apt autoremove
  268  gm
  269  docker 
  270  sudo systemctl enable docker
  271  sudo systemctl restart docker
  272  docker
  273  docker build
  274  cat /etc/passwd
  275  useradd -g docker bingjie
  276  ls
  277  yarn dev
  278  git status
  279  git commit -am "WIP: bugs"
  280  git flow feature publish
  281  git diff
  282  yarn dev
  283  cd..
  284  cd 
  285  cd ..
  286  ld
  287  ls
  288  cd bingjie/
  289  ls
  290  cd workspace/
  291  ls
  292  cd testBJ/
  293  ls
  294  git clone git@gitlab.com:kellydeli/audit-app.git
  295  ls
  296  cd audit-app/
  297  ls
  298  yarn dev
  299  npm build-desktop-dev
  300  gulp build:dev --kdBuildTarget=staging
  301  npm install gulp
  302  cd ../audit-server/
  303  yarn watch
  304  cd workspace/audit-app/
  305  yarn dev
  306  ls
  307  tar xzvf terminator-1.90.tar.gz 
  308  cd terminator-1.90/
  309  ls
  310  sudo ./setup.py install
  311  terminator
  312  sudo ./setup.py install
  313  terminator
  314  sudo add-apt-repository ppa:gnome-terminator
  315  sudo apt-get update
  316  sudo apt-get install terminator
  317  terminator
  318  ls
  319  cd workspace/
  320  ls
  321  cd testBJ/
  322  ls
  323  git clone git@gitlab.com:kellydeli/audit-server.git
  324  ls
  325  cd audit-server/
  326  ls
  327  sudo apt-get install graphicsmagick wkhtmltopdf
  328  sudo npm -g install gulp bower
  329  yarn
  330  git submodule init && git submodule update --remote
  331  bower install
  332  yarn dev
  333  gulp watch
  334  yarn dev
  335  yarn build:dev
  336  ps aux | grep node
  337  kill -9 19277
  338  ps aux | grep node
  339  kill -9 19277
  340  ps aux | grep node
  341  kill -9 9481 29482 19278
  342  ps aux | grep node
  343  kill -9 19267
  344  ps aux | grep node
  345  crontab -a
  346  crontab -l
  347  crontab -e
  348  ls
  349  cd workspace/
  350  ls
  351  git clone git@gitlab.com:kellydeli/kiosk-intranet.git
  352  ls
  353  cd kiosk-intranet/
  354  ls
  355  sudo start nodejs-intranet
  356  ls
  357  cd ..
  358  ls
  359  git clone git@gitlab.com:kellydeli/kiosk-intranet.git
  360  ls
  361  npm install
  362  git flow init -d
  363  npm run dev
  364* 
  365  npm run dev
  366  mkdir log
  367  npm run dev
  368  node -v
  369  nvm
  370  nvm --help
  371  nvm list
  372  nvm remote-list
  373  nvm ls-remot
  374  nvm ls-remote
  375  nvm use v6.10.0
  376  nvm install v6.10.0
  377  rm -rf node_modules
  378  node -v
  379  yarn
  380  npm install
  381  node -v
  382  npm run dev
  383  bower install
  384  npm run dev

```


******************test2
 history
    1  ls
    2  node -v
    3  nvm
    4  curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash
    5  vi ~/.extra
    6  exit
    7  nvm
    8  node -v
    9  vi ~/.extra 
   10  vscode-insider-update 
   11  code-insiders .
   12  cd packages/pops-broker/
   13  docker-compose up -d
   14  sudo gpasswd -a $SUDO_USER docker
   15  groupadd docker
   16  gpasswd -a $SUDO_USER docker
   17  whoami
   18  gpasswd -a bingjie docker
   19  sudo gpasswd -a bingjie docker
   20  docker-compose up
   21  docker
   22  sudo systemctl restart docker
   23  docker-compose up
   24  sudo systemctl status docker
   25  sudo docker-compose up
   26  docker ps
   27  sudo reboot
   28  ls
   29  node -v
   30  which node
   31  nvm
   32  nvm install node
   33  node -v
   34  ls
   35  git status
   36  git flow feature start POPS-391/apply-amin-length
   37  git checkout develop 
   38  git branch -d feature/POPS-391/apply-amin-length
   39  git fetch -p
   40  cat /etc/mongod.conf 
   41  vi ~/.extra 
   42  cat ~/.ssh/id_rsa.pub
   43  xclip -sel clip < ~/.ssh/id_rsa.pub
   44  ls
   45  cd workspace/
   46  ls
   47  git clone git@gitlab.com:kellydeli/pops.git
   48  ls
   49  cd pops/
   50  ls
   51  git flow init -d
   52  cd ::
   53  cd ..
   54  ls
   55  git clone https://github.com/mathiasbynens/dotfiles
   56  cd dotfiles/
   57  ls
   58  ./bootstrap.sh 
   59  ls
   60  cd ..
   61  ls
   62  cd pops/
   63  ls
   64  docker ps
   65  ls
   66  git clone git@gitlab.com:kellydeli/audit-app.git
   67  cd audit-app/
   68  code-insiders .
   69  ll
   70  cd pops-kiosk
   71  la
   72  npm run build:dev
   73  npm run dev
   74  docker
   75  docker ps
   76  cd workspace/pops/packages/pops-broker/
   77  docker-compose up
   78  cd ../../
   79  code-insiders ,
   80  code-insiders .
   81  cd ../
   82  *
   83  ll
   84  la
   85  cd
   86  la
   87  cd workspace/
   88  la
   89  cd pops/
   90  la
   91  cd packages/
   92  la
   93  cd pops-backoffice/
   94  cd ..
   95  la
   96  cd pops-backoffice/
   97  npm run dev
   98  npm run build:dev
   99  npm run dev
  100  docker ps
  101  cd pops-kiosk-app/
  102  ll
  103  npm run server:dev
  104  npm run build:dev
  105  npm run dev
  106  npm run server:dev
  107  ll
  108  cd ../../
  109  ls
  110  cd ..
  111  ssh -p 2244 kdadmin@94.23.109.100
  112  scp -P 2244 kdadmin@94.23.109.100:~/dump/auditmanager.tar.gz .
  113  tar xvzf auditmanager.tar.gz 
  114  ll
  115  pwd
  116  cd
  117  cd workspace/
  118  ll
  119  cd pops/
  120  ll
  121  cd packages/
  122  ll
  123  la
  124  cd pops-kiosk-app/
  125  npm run serve:dev
  126  vi package.json 
  127  npm run server:dev
  128  mongo
  129  ll
  130  cd ..
  131  ll
  132  touch printer_mock.sh
  133  subl printer_mock.sh 
  134  chmod +x printer_mock.sh 
  135  ll
  136  la
  137  ./printer_mock.sh 
  138  gulp watch
  139  ll
  140  lq
  141  ll
  142  la
  143  cd ..
  144  cd ../..
  145  la
  146  ll
  147  la
  148  git clone git@gitlab.com:kellydeli/audit-server.git
  149  la
  150  cd audit-server/
  151  la
  152  yarn dev
  153  ll
  154  ls -l
  155  npm install
  156  yarn dev
  157  sudo apt-get install graphicsmagick
  158  sudo apt-get install wkhtmltopdf
  159  yarn dev
  160  npm run build:dev
  161  vi package.json 
  162  npm run build:dev
  163  sudo npm -g install gulp apidoc bower
  164  yarn
  165  git submodule init && git submodule update --remote
  166  bower install
  167  yarn dev
  168  yarn build:dev
  169  yarn dev
  170  gulp watch
  171  cd ..
  172  ls
  173  cd audit-app/
  174  ls
  175  webpack -d --progress --colors --target node-webkit
  176  yarn dev
  177  yarn
  178  yarn dev
  179  npm install gulp -g
  180  yarn
  181  yarn dev
  182  git submodule init
  183  git submodule update --remote
  184  yarn dev
  185  ls
  186  yarn dev
  187  ls
  188  cd workspace/
  189  ls
  190  cd pops
  191  ls
  192  cd ..
  193  ls
  194  cd audit-server/
  195  ls
  196  yarn dev
  197  gulp watch
  198  apt install fctix
  199  sudo apt install fctix
  200  fcitx reload
  201  sudo fcitx reload
  202  ls
  203  cd workspace/
  204  ls
  205  mkdir testBJ
  206  ls
  207  cd testBJ/
  208  git clone https://github.com/babajuer/heroNG2.git heroNG2
  209  ls
  210  cd heroNG2/
  211  ls
  212  npm start
  213  npm install
  214  npm start
  215  ls
  216  npm run build:dev
  217  npm run dev
  218  npm run build:dll:dev
  219  npm run build:app:watch
  220  ls
  221  cd packages/
  222  ls
  223  cd pops-kiosk
  224  npm run build:dev
  225  npm run dev
  226  npm run build:dev
  227  npm run bootstrap
  228  yarn dev
  229  git pull
  230  yarn dev
  231  git status
  232  yarn run commit
  233  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  234  git config --global user.email "bingjie.fang@kellydeli.com"
  235  git config --global user.name "Bingjie FANG"
  236  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  237  sudo apt install rng-tools
  238  gpg --help
  239  gpg --gen-key6
  240  gpg --gen-key
  241  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  242  git status
  243  git push origin develop 
  244  yarn dev
  245  git flow feature start AUD-48/empty-page
  246  git flow init -d
  247  git stash
  248  git flow init -d
  249  git flow feature start AUD-48/empty-page
  250  git stash pop
  251  git statusl
  252  git status
  253  yarn dev
  254  sudo apt-get install graphicsmagick wkhtmltopdf
  255  sudo apt autoremove
  256  sudo apt-get update
  257  sudo apt-get install -y --no-install-recommends     linux-image-extra-$(uname -r)     linux-image-extra-virtual
  258  sudo apt-get install -y --no-install-recommends     apt-transport-https     ca-certificates     curl     software-properties-common
  259  sudo add-apt-repository        "deb https://apt.dockerproject.org/repo/ \
  260         ubuntu-$(lsb_release -cs) \
  261         main"
  262  sudo apt-get update
  263  sudo apt remove docker.io
  264  sudo apt autoclean
  265  sudo apt-get -y install docker-engine
  266  sudo apt-get install graphicsmagick wkhtmltopdf
  267  sudo apt autoremove
  268  gm
  269  docker 
  270  sudo systemctl enable docker
  271  sudo systemctl restart docker
  272  docker
  273  docker build
  274  cat /etc/passwd
  275  useradd -g docker bingjie
  276  ls
  277  yarn dev
  278  git status
  279  git commit -am "WIP: bugs"
  280  git flow feature publish
  281  git diff
  282  yarn dev
  283  cd..
  284  cd 
  285  cd ..
  286  ld
  287  ls
  288  cd bingjie/
  289  ls
  290  cd workspace/
  291  ls
  292  cd testBJ/
  293  ls
  294  git clone git@gitlab.com:kellydeli/audit-app.git
  295  ls
  296  cd audit-app/
  297  ls
  298  yarn dev
  299  npm build-desktop-dev
  300  gulp build:dev --kdBuildTarget=staging
  301  npm install gulp
  302  cd ../audit-server/
  303  yarn watch
  304  cd workspace/audit-app/
  305  yarn dev
  306  ls
  307  tar xzvf terminator-1.90.tar.gz 
  308  cd terminator-1.90/
  309  ls
  310  sudo ./setup.py install
  311  terminator
  312  sudo ./setup.py install
  313  terminator
  314  sudo add-apt-repository ppa:gnome-terminator
  315  sudo apt-get update
  316  sudo apt-get install terminator
  317  terminator
  318  ls
  319  cd workspace/
  320  ls
  321  cd testBJ/
  322  ls
  323  git clone git@gitlab.com:kellydeli/audit-server.git
  324  ls
  325  cd audit-server/
  326  ls
  327  sudo apt-get install graphicsmagick wkhtmltopdf
  328  sudo npm -g install gulp bower
  329  yarn
  330  git submodule init && git submodule update --remote
  331  bower install
  332  yarn dev
  333  gulp watch
  334  yarn dev
  335  yarn build:dev
  336  ps aux | grep node
  337  kill -9 19277
  338  ps aux | grep node
  339  kill -9 19277
  340  ps aux | grep node
  341  kill -9 9481 29482 19278
  342  ps aux | grep node
  343  kill -9 19267
  344  ps aux | grep node
  345  crontab -a
  346  crontab -l
  347  crontab -e
  348  cd ..
  349  git clone git@gitlab.com:kellydeli/kiosk-api.git
  350  cd kiosk-api/
  351  ls
  352  yarn bootstrap
  353  yarn
  354  npm install
  355  git flow init -d
  356  yarn
  357  yarn bootstarp
  358  yarn bootstrap
  359  cd packages/api-entry/
  360  yarn docker:build
  361  cd ../api-pops/
  362  yarn docker:build
  363  cd ../../
  364  cd docker/
  365  docker-compose up -d




******************test3

$ history
    1  ls
    2  node -v
    3  nvm
    4  curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash
    5  vi ~/.extra
    6  exit
    7  nvm
    8  node -v
    9  vi ~/.extra 
   10  vscode-insider-update 
   11  code-insiders .
   12  cd packages/pops-broker/
   13  docker-compose up -d
   14  sudo gpasswd -a $SUDO_USER docker
   15  groupadd docker
   16  gpasswd -a $SUDO_USER docker
   17  whoami
   18  gpasswd -a bingjie docker
   19  sudo gpasswd -a bingjie docker
   20  docker-compose up
   21  docker
   22  sudo systemctl restart docker
   23  docker-compose up
   24  sudo systemctl status docker
   25  sudo docker-compose up
   26  docker ps
   27  sudo reboot
   28  ls
   29  node -v
   30  which node
   31  nvm
   32  nvm install node
   33  node -v
   34  ls
   35  git status
   36  git flow feature start POPS-391/apply-amin-length
   37  git checkout develop 
   38  git branch -d feature/POPS-391/apply-amin-length
   39  git fetch -p
   40  cat /etc/mongod.conf 
   41  vi ~/.extra 
   42  cat ~/.ssh/id_rsa.pub
   43  xclip -sel clip < ~/.ssh/id_rsa.pub
   44  ls
   45  cd workspace/
   46  ls
   47  git clone git@gitlab.com:kellydeli/pops.git
   48  ls
   49  cd pops/
   50  ls
   51  git flow init -d
   52  cd ::
   53  cd ..
   54  ls
   55  git clone https://github.com/mathiasbynens/dotfiles
   56  cd dotfiles/
   57  ls
   58  ./bootstrap.sh 
   59  ls
   60  cd ..
   61  ls
   62  cd pops/
   63  ls
   64  docker ps
   65  ls
   66  git clone git@gitlab.com:kellydeli/audit-app.git
   67  cd audit-app/
   68  code-insiders .
   69  ll
   70  cd pops-kiosk
   71  la
   72  npm run build:dev
   73  npm run dev
   74  docker
   75  docker ps
   76  cd workspace/pops/packages/pops-broker/
   77  docker-compose up
   78  cd ../../
   79  code-insiders ,
   80  code-insiders .
   81  cd ../
   82  *
   83  ll
   84  la
   85  cd
   86  la
   87  cd workspace/
   88  la
   89  cd pops/
   90  la
   91  cd packages/
   92  la
   93  cd pops-backoffice/
   94  cd ..
   95  la
   96  cd pops-backoffice/
   97  npm run dev
   98  npm run build:dev
   99  npm run dev
  100  docker ps
  101  cd pops-kiosk-app/
  102  ll
  103  npm run server:dev
  104  npm run build:dev
  105  npm run dev
  106  npm run server:dev
  107  ll
  108  cd ../../
  109  ls
  110  cd ..
  111  ssh -p 2244 kdadmin@94.23.109.100
  112  scp -P 2244 kdadmin@94.23.109.100:~/dump/auditmanager.tar.gz .
  113  tar xvzf auditmanager.tar.gz 
  114  ll
  115  pwd
  116  cd
  117  cd workspace/
  118  ll
  119  cd pops/
  120  ll
  121  cd packages/
  122  ll
  123  la
  124  cd pops-kiosk-app/
  125  npm run serve:dev
  126  vi package.json 
  127  npm run server:dev
  128  mongo
  129  ll
  130  cd ..
  131  ll
  132  touch printer_mock.sh
  133  subl printer_mock.sh 
  134  chmod +x printer_mock.sh 
  135  ll
  136  la
  137  ./printer_mock.sh 
  138  gulp watch
  139  ll
  140  lq
  141  ll
  142  la
  143  cd ..
  144  cd ../..
  145  la
  146  ll
  147  la
  148  git clone git@gitlab.com:kellydeli/audit-server.git
  149  la
  150  cd audit-server/
  151  la
  152  yarn dev
  153  ll
  154  ls -l
  155  npm install
  156  yarn dev
  157  sudo apt-get install graphicsmagick
  158  sudo apt-get install wkhtmltopdf
  159  yarn dev
  160  npm run build:dev
  161  vi package.json 
  162  npm run build:dev
  163  sudo npm -g install gulp apidoc bower
  164  yarn
  165  git submodule init && git submodule update --remote
  166  bower install
  167  yarn dev
  168  yarn build:dev
  169  yarn dev
  170  gulp watch
  171  cd ..
  172  ls
  173  cd audit-app/
  174  ls
  175  webpack -d --progress --colors --target node-webkit
  176  yarn dev
  177  yarn
  178  yarn dev
  179  npm install gulp -g
  180  yarn
  181  yarn dev
  182  git submodule init
  183  git submodule update --remote
  184  yarn dev
  185  ls
  186  yarn dev
  187  ls
  188  cd workspace/
  189  ls
  190  cd pops
  191  ls
  192  cd ..
  193  ls
  194  cd audit-server/
  195  ls
  196  yarn dev
  197  gulp watch
  198  apt install fctix
  199  sudo apt install fctix
  200  fcitx reload
  201  sudo fcitx reload
  202  ls
  203  cd workspace/
  204  ls
  205  mkdir testBJ
  206  ls
  207  cd testBJ/
  208  git clone https://github.com/babajuer/heroNG2.git heroNG2
  209  ls
  210  cd heroNG2/
  211  ls
  212  npm start
  213  npm install
  214  npm start
  215  ls
  216  npm run build:dev
  217  npm run dev
  218  npm run build:dll:dev
  219  npm run build:app:watch
  220  ls
  221  cd packages/
  222  ls
  223  cd pops-kiosk
  224  npm run build:dev
  225  npm run dev
  226  npm run build:dev
  227  npm run bootstrap
  228  yarn dev
  229  git pull
  230  yarn dev
  231  git status
  232  yarn run commit
  233  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  234  git config --global user.email "bingjie.fang@kellydeli.com"
  235  git config --global user.name "Bingjie FANG"
  236  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  237  sudo apt install rng-tools
  238  gpg --help
  239  gpg --gen-key6
  240  gpg --gen-key
  241  git commit -am "fix(KioskDetailAuditInfoService): managerMessage is undefined in certain cases"
  242  git status
  243  git push origin develop 
  244  yarn dev
  245  git flow feature start AUD-48/empty-page
  246  git flow init -d
  247  git stash
  248  git flow init -d
  249  git flow feature start AUD-48/empty-page
  250  git stash pop
  251  git statusl
  252  git status
  253  yarn dev
  254  sudo apt-get install graphicsmagick wkhtmltopdf
  255  sudo apt autoremove
  256  sudo apt-get update
  257  sudo apt-get install -y --no-install-recommends     linux-image-extra-$(uname -r)     linux-image-extra-virtual
  258  sudo apt-get install -y --no-install-recommends     apt-transport-https     ca-certificates     curl     software-properties-common
  259  sudo add-apt-repository        "deb https://apt.dockerproject.org/repo/ \
  260         ubuntu-$(lsb_release -cs) \
  261         main"
  262  sudo apt-get update
  263  sudo apt remove docker.io
  264  sudo apt autoclean
  265  sudo apt-get -y install docker-engine
  266  sudo apt-get install graphicsmagick wkhtmltopdf
  267  sudo apt autoremove
  268  gm
  269  docker 
  270  sudo systemctl enable docker
  271  sudo systemctl restart docker
  272  docker
  273  docker build
  274  cat /etc/passwd
  275  useradd -g docker bingjie
  276  ls
  277  yarn dev
  278  git status
  279  git commit -am "WIP: bugs"
  280  git flow feature publish
  281  git diff
  282  yarn dev
  283  cd..
  284  cd 
  285  cd ..
  286  ld
  287  ls
  288  cd bingjie/
  289  ls
  290  cd workspace/
  291  ls
  292  cd testBJ/
  293  ls
  294  git clone git@gitlab.com:kellydeli/audit-app.git
  295  ls
  296  cd audit-app/
  297  ls
  298  yarn dev
  299  npm build-desktop-dev
  300  gulp build:dev --kdBuildTarget=staging
  301  npm install gulp
  302  cd ../audit-server/
  303  yarn watch
  304  cd workspace/audit-app/
  305  yarn dev
  306  ls
  307  tar xzvf terminator-1.90.tar.gz 
  308  cd terminator-1.90/
  309  ls
  310  sudo ./setup.py install
  311  terminator
  312  sudo ./setup.py install
  313  terminator
  314  sudo add-apt-repository ppa:gnome-terminator
  315  sudo apt-get update
  316  sudo apt-get install terminator
  317  terminator
  318  ls
  319  cd workspace/
  320  ls
  321  cd testBJ/
  322  ls
  323  git clone git@gitlab.com:kellydeli/audit-server.git
  324  ls
  325  cd audit-server/
  326  ls
  327  sudo apt-get install graphicsmagick wkhtmltopdf
  328  sudo npm -g install gulp bower
  329  yarn
  330  git submodule init && git submodule update --remote
  331  bower install
  332  yarn dev
  333  gulp watch
  334  yarn dev
  335  yarn build:dev
  336  ps aux | grep node
  337  kill -9 19277
  338  ps aux | grep node
  339  kill -9 19277
  340  ps aux | grep node
  341  kill -9 9481 29482 19278
  342  ps aux | grep node
  343  kill -9 19267
  344  ps aux | grep node
  345  crontab -a
  346  crontab -l
  347  crontab -e
  348  cd ../api-entry/
  349  cat /etc/docker/daemon.json 
  350  docker login kellydeli.net:5000
  351  cd ../../
  352  cd docker/
  353  docker-compose up -d
  354  ls
  355  docker-compose -f docker-compose.local.yml up -d
  356  docker ps





