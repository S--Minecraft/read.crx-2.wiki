config.html
```diff
--- view/config - original.html Sun Feb 01 15:06:38 2015
+++ view/config.html    Wed Mar 18 18:53:12 2015
@@ -213,6 +213,20 @@
           </label>
         </div>
       </section>
+      <section>
+        <h2>2ch.netのスレッド読み込み形式</h2>
+        <div>
+          <label>
+            <input checked class="direct" name="format_2chnet" type="radio" value="html">
+            html形式
+          </label>
+          <br>
+          <label>
+            <input class="direct" name="format_2chnet" type="radio" value="dat">
+            dat形式(要Proxy)
+          </label>
+        </div>
+      </section>
     </div>
     <template id="template_ninja_item">
       <div class="ninja_item">
```

app.js
```diff
--- app - original.js	Sun Feb 01 15:06:38 2015
+++ app.js	Wed Mar 18 18:57:31 2015
@@ -300,7 +300,8 @@
             default_mail: "",
             popup_trigger: "click",
             theme_id: "default",
-            user_css: ""
+            user_css: "",
+            format_2chnet: "html"
         };
         return Config;
     })();
```

app_core.js
```diff
--- app_core - (6-825).js	Tue Mar 17 12:50:02 2015
+++ app_core.js	Wed Mar 18 19:59:21 2015
@@ -2582,11 +2582,17 @@
           charset: "EUC-JP"
         };
       case "2ch.net":
-        return {
-          //path: "http://" + tmp[1] + "/" + tmp[3] + "/dat/" + tmp[4] + ".dat",
-          path: tmp[0],
-          charset: "Shift_JIS"
-        };
+        if (app.config.get("format_2chnet") === "dat") {
+          return {
+            path: "http://" + tmp[1] + "/" + tmp[3] + "/dat/" + tmp[4] + ".dat",
+            charset: "Shift_JIS"
+          };
+        } else {
+          return {
+            path: tmp[0],
+            charset: "Shift_JIS"
+          };
+        }
       case "bbspink.com":
         return {
           //path: "http://" + tmp[1] + "/" + tmp[3] + "/dat/" + tmp[4] + ".dat",
@@ -2619,7 +2625,11 @@
       case "shitaraba.net":
         return Thread._parseJbbs(text);
       case "2ch.net":
-        return Thread._parseNet(text);
+        if (app.config.get("format_2chnet") === "dat") {
+          return Thread._parseCh(text);
+        } else {
+          return Thread._parseNet(text);
+        }
       case "bbspink.com":
         return Thread._parseNet(text);
       default:
```