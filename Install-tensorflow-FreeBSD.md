## todo
- Available package system in the server
  - bash -c "$(curl -fsSL https://raw.githubusercontent.com/bellflower2015/pspkg/master/setup.bash)"
  - [さくらのレンタルサーバ（スタンダード）でportsとpkgngを使って超簡単インストールツールを作ってみた - Qiita](http://qiita.com/bellflower2015/items/4aa2f388a29b1702dc0e)
  - didn't work with bsd.port.mk", line 1042: Unknown directiv when pspkg --install lang/python36
- Install Python 3.6.1 from source

>    ./configure --prefix=$HOME/local/python
>    gmake -j8 && gmake -j8 install
>    ln python3 python
- .bashrc
> .  export PYTHON=$HOME/local/python/bin/python3
> .  export PATH=$HOME/local/python/bin:$PATH
> .  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/local/python/lib
> .  which pip3 /home/monaos/local/python/bin/pip3

- numpy
  - $ pip3 install numpy


- install tensorflow from source
  - on mac
> .   git clone https://github.com/tensorflow/tensorflow.git
> .   cd tensorflow
> .   git checkout v1.1.0
  - scp it to freebsd