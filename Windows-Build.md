npm, Bundler, ImageMagick, ClamAV のインストールが必要(もちろん、パスを通す)  
ImageMagickのPATHが`%SystemRoot%\system32`より前に来るようにする必要がある（`convert`コマンドが被っているため）  
環境変数`CHROME_LOCATION`にchrome.exeの場所を指定する必要あり  
環境変数`read.crx-2-id`にread.crxのデバッグ時のidを指定する必要があるかもしれない  

MinGWが必要かもしれない

```
freshclam

git clone --recursive git://github.com/eru/read.crx-2.git

cd read.crx-2

npm install
bundle install

bundle exec rake
bundle exec rake pack
bundle exec rake clean
```

## rakeファイル修正関連参考

[Haml文字コード](http://yuuxxxx.hatenablog.com/entry/2013/01/28/110728)
[SCSS文字コード](http://blog.shg25.com/?p=97)