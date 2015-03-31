module.js 687行目のあとに
```javascript
    this.$element.find(".button_change_netsc").on("click", (function(_this) {
      var sc = /http:\/\/\w+\.2ch\.sc\/\w+\/(.*?)/;
      var net = /http:\/\/\w+\.2ch\.net\/\w+\/(.*?)/;
      var oldurl = _this.$element.attr("data-url");
      var newurl;
      var newtab;
     
      return function() {
        if(sc.test(oldurl)) {
          newurl = oldurl.replace(".2ch.sc/",".2ch.net/");
        } else if (net.test(oldurl)) {
          newurl = oldurl.replace(".2ch.net/",".2ch.sc/");
        } else {
          return;
        }
        if(app.config.get("button_change_netsc_newtab") === "on") {
          newtab = true;
        } else {
          newtab = false;
        }
        app.message.send("open", {
          url: newurl,
          new_tab: newtab
        });
      };
    })(this));
```
を入れて、app.js　304行目を
```javascript
            format_2chnet: "html",
```
に書き換えて、その後に
```javascript
            button_change_netsc_newtab: "off"
```
を入れる
thread.html　36行目のあとに
```html
          <li class="button_change_netsc">2ch.net/2ch.scに切り替え</li>
```
入れて、config.html　84行目のあとに
```html
          <br>
          <label>
            <input class="direct" name="button_change_netsc_newtab" type="checkbox">2ch netとscの切り替え時に新しいタブで開く</input>
          </label>
```
を書く