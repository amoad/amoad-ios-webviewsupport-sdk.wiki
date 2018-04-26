<img src="https://www.amoad.com/images/logo.png">

# AMoAd WebViewSupport SDK for iOS

## 対応バージョン
iOS 8.0 以降、 Xcode 9 以降

## 導入方法

1. Xcode プロジェクトに AMoAdWebViewSupport.framework をドラッグ＆ドロップで追加します。

![](Images/AddFramework.png)

2. Build Settings の Framework Search Paths に AMoAdWebViewSupport.framework のパスを追加します。

![](Images/FrameworkSearchPaths.png)

3. Build Phases の Copy Files に AMoAdWebViewSupport.framework を追加します。

![](Images/CopyFiles.png)

## アプリ側の実装手順

1. WKWebView を継承したカスタムクラスを作成し、 AMoAdWebViewSupport インスタンスを生成します。

```swift
import UIKit
import WebKit
import AMoAdWebViewSupport

class MyWebView: WKWebView {

    private var support: AMoAdWebViewSupport!

    required init?(coder: NSCoder) {
        super.init(coder: coder)
        self.support = AMoAdWebViewSupport(webView: self)
    }

    override init(frame: CGRect, configuration: WKWebViewConfiguration) {
        super.init(frame: frame, configuration: configuration)
        self.support = AMoAdWebViewSupport(webView: self)
    }
}
```

2. didMoveToWindow をオーバーライドし、 AMoAdWebViewSupport の webViewDidMoveToWindow を呼んでください。

```swift
    override func didMoveToWindow() {
        super.didMoveToWindow()
        self.support.webViewDidMoveToWindow()
    }
```

3. [実装例](https://esa-pages.io/p/sharing/5063/posts/1109/2aaa08de64ac291fb19d.html)を参考に、広告 ID を WebView に渡すための実装を行ってください。

4. 作成したカスタムクラスを通して、広告を表示します。

```swift
import UIKit

class ViewController: UIViewController {

    private let url = URL(string: "https://example.com/ad.html")!
    private var webView: MyWebView!

    override func viewDidLoad() {
        self.webView = MyWebView()
        self.webView.load(URLRequest(url: url))
    }
}
```

## Web ページ側の実装手順

1. 管理画面から InView 検知タグを取得します。

![](Images/InViewTag.png)

2. Web ページの \<head> 内に InView 検知タグを設置します。

```html
<head>
    <!-- InView 検知タグ ( data-sid 属性にアドタグの sid を指定します ) -->
    <script src="https://j.amoad.com/js/viewability.js" type="text/javascript" charset="utf-8" data-sid="62056d310111552c000000..."></script>
</head>
```

3. [実装例](https://esa-pages.io/p/sharing/5063/posts/1109/2aaa08de64ac291fb19d.html)を参考に、アプリから広告 ID を受け取るための実装を行ってください。
