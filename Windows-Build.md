npm, Bundler, ImageMagick のインストールが必要
ImageMagickのPATHが`%SystemRoot%\system32`より前に来るようにする必要がある（`convert`コマンドが被っているため）

```
git clone --recursive git://github.com/eru/read.crx-2.git

cd read.crx-2

npm install
bundle install

bundle exec rake (エラーが出るが無視)
bundle exec rake
```
