# Kyodo News Metadata Editor

**This application became obsolete as Kyodo News radio fax service ceased operation as per [their official announcement](https://www.kyodonews.jp/information/331.html):**

> 共同通信社は４月１日、遠洋を航行する船舶向けに提供しているニュースサービスを、衛星通信によるメール配信に一本化しました。これまで鹿児島県から発信していた短波無線ファクス放送（コールサイン：ＪＳＣ）は、３月３１日に終了しています。利用船の大幅な減少や送信機器の老朽化などを理由に、１９６４年から６２年間続いた同社の短波ファクス運用は幕を閉じました。短波ファクスのみを利用していた遠洋漁船に対しても終了を通知し、メール受信への移行を促していました。

This is a useless application for all the people except me. Well, maybe there will be someone who would find it useful.

This is a part of personal [Kyodo News radio faxes collection](https://kyodonewsradiofax.wordpress.com/). It is designed
to manage titles for the posts on the site, add metadata to the image and help keep the track of increasing numbers.

Here's an example screenshot of this piece of software:

![Kyodo News Metadata Editor](screenshots/kyodo-meta-screenshot.png?raw=true)

C API is used for GTK+. To make this application nice and shiny GTKMM could be employed, but currently this porting is
out of scope.

# Building

This software is designed to run in Linux using GTK+ as GUI framework. In theory it could run on any platform which has
GTK+ support, but there's no plan to test that on my side.

Required libraries are GTK+3.0, JsonCpp and Exiv2.

Creade `build` directory, enter it, type `cmake ..`, then type `make` and that's it.

