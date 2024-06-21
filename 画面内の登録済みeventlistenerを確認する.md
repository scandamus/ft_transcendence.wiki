ChromeのdevToolで使える`getEventListeners()`で一覧表示するのが早そう。  
このコードをコンソールに貼り付けるとリスト表示される
```
(function() {
// 対象となるすべてのイベントタイプ
const eventTypes = [
"click", "dblclick", "mouseup", "mousedown", "mouseover", "mouseout",
"mouseenter", "mouseleave", "mousemove", "keydown", "keyup", "keypress",
"change", "input", "submit", "focus", "blur", "resize", "scroll",
"load", "unload", "abort", "error", "drag", "dragstart", "dragend",
"dragover", "dragenter", "dragleave", "dragexit", "drop", "contextmenu"
];

// 全ての要素を対象にする
const allElements = document.querySelectorAll('*');

// 結果を格納するオブジェクト
const listeners = [];

allElements.forEach(element => {
    eventTypes.forEach(type => {
        const eventListeners = getEventListeners(element);
        if (eventListeners[type]) {
            eventListeners[type].forEach(listener => {
                listeners.push({
                    element: element,
                    innerTxt: element.innerHTML,
                    type: type,
                    listener: listener.listener,
                    useCapture: listener.useCapture
                });
            });
        }
    });
});

console.log(listeners);
})();
```
<img width="638" alt="" src="https://github.com/scandamus/ft_transcendence/assets/24986912/b4533700-e401-4e0a-b236-2af79af1a661">

removeEventListerする際に、addされていたイベントと同じ数のremoveが走るかカウントはしているが  
実際にremoveされたか確認することができない（返り値などで成功/失敗を確認する手段がない）ので  
devToolで確認するしかないらしい。  
「要素」タブの「イベントリスナー」から確認するには該当要素をgrabしていくことになるらしく、あまり現実的ではない
