# Streamlitチュートリアル説明資料

## 目次  
　1.　[Streamlitとは？](#anchor1)  
　2.　[テキスト表示コンポーネント](#anchor2)  
　3.　[データ表示コンポーネント](#anchor3)  
　4.　[入力ウィジェット（インタラクティブコンポーネント）](#anchor4)  
　5.　[レイアウトコンポーネント](#anchor5)  
　6.　[ステータス表示コンポーネント](#anchor6)  
　7.　[まとめ](#anchor7)

<a id="anchor1"></a>
## 1. Stramlitとは？  
　**Pythonで簡単にWebアプリケーションを構築できるオープンソースフレームワーク**です。  
バックエンドの詳しい知識がなくても、少ないコード量で、データの可視化や双方向性のあるUIを作成できます。今回はその中でも５種類の[コンポーネント](https://docs.kanaries.net/ja/topics/Streamlit/streamlit-components)とそれに関わる各３～４種類ほどの[ウィジェット](https://www.issoh.co.jp/tech/details/3321/#:~:text=%E3%82%A6%E3%82%A3%E3%82%B8%E3%82%A7%E3%83%83%E3%83%88%E3%81%AF%E3%80%81%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%A8%E3%81%AE,%E4%BE%BF%E5%88%A9%E3%81%AA%E3%83%84%E3%83%BC%E3%83%AB%E3%81%A8%E3%81%AA%E3%82%8A%E3%81%BE%E3%81%99%E3%80%82)を紹介します。（※Streamlitを使うためにまず_import streamlit as st_を記述してください。）

<a id="anchor2"></a>
## 2. テキスト表示コンポーネント
### ・主なウィジェット  
　**①　st.title()**  
　　タイトルを表示します。 

　**コード例**    
  　　_st.title_("Hello 川畑先生!")

　**②　st.header() / st.subheader()**  
　　セクションタイトルを表示します。  

　**コード例**  
　　_st.header_("Pythonの説明")  
　　_st.subheader_("Pythonの歴史")  

　**③　st.markdown()**  
　　Markdown形式でテキストを表示できます。HTMLも一部利用可能です。  

　**コード例**  
　　_st.markdown_("""  
　　### Streamlitとは？  
　　- Pythonで簡単にWebアプリを作れる  
　　- データサイエンスの可視化に最適  
　　- \*\*コードを書く → アプリが動く\*\*  
　　""")  

<a id="anchor3"></a>
## 3. データ表示コンポーネント
### ・主なウィジェット  
　**①　st.dataframe()**  
　　インタラクティブな表形式でデータを表示します。 

　**コード例**  
  　　_import pandas as pd_  
  　　_df = pd.DataFrame_({
    "名前": ["Aさん", "Bさん", "Cさん"],
    "スコア": [85, 90, 78]
})  
　　_st.dataframe(df)_

　**②　st.table()**  
　　静的な表を表示します。 

　**コード例**  
  　　_import pandas as pd_  
  　　_df = pd.DataFrame_({
    "名前": ["Aさん", "Bさん", "Cさん"],
    "スコア": [85, 90, 78]
})_  
　　_st.table(df)_

　**③　st.line_chart(), st.bar_chart(), st.area_chart()**  
　　簡単にグラフを描画できます。 

　**コード例**  
  　　_import numpy as np_  
  　　_chart_data = pd.DataFrame_(
    _np.random.randn_(20, 3),
    _columns_=['A', 'B', 'C']
)  
　　_st.line_chart(chart_data)_  
　　_st.bar_chart(chart_data)_  
　　_st.area_chart(chart_data)_  
　　_st.table(df)_

<a id="anchor4"></a>
## 4. 入力ウィジェット（インタラクティブコンポーネント）
### ・主なウィジェット  
　**①　st.text_input()**  
　　テキスト入力ボックスを作成します。 

　**コード例**  
  　　_name = st.text_input("お名前を入力してください：")_  
  　　_st.write(f"こんにちは、{name}さん！")_

　**②　st.slider()**  
　　数値スライダーで値を選択できます。  

　**コード例**  
　　_age = st.slider_("年齢を選択してください", 0, 100, 25)  
　　_st.write_(f"あなたの年齢：{age}")_  

　**③　st.selectbox()**  
　　選択肢から一つを選択できます。  

　**コード例**  
　　_option = st.selectbox(_  
　　_"好きなフルーツを選んでください",_   
　　_["りんご", "バナナ", "みかん"])_  
　　_st.write(f"あなたの選択：{option}")_  

　**④　 st.checkbox() / st.radio()**  
　　チェックボックスやラジオボタンで選択を受け取ります。  

　**コード例**  
　　_agree = st.checkbox_("利用規約に同意します")  
　　_if agree_:  
　　_st.write_("ありがとうございます！")  

　　_genre = st.radio_("好きなジャンルを選択：", ("SF", "アクション", "コメディ"))  
　　_st.write(f"選択ジャンル：{genre}")_  

<a id="anchor5"></a>
## 5. レイアウトコンポーネント
### ・主なウィジェット  
　**①　st.sidebar**  
　　サイドバーにウィジェットを配置します。 

　**コード例**  
  　　_option = st.sidebar.selectbox_(  
　　　"サイドバーのメニュー",  
　　　["ホーム", "データ", "設定"])  

　　　_st.write(f"現在のページ：{option}")_  

　**②　st.columns()**  
　　複数列にレイアウトを分割します。  

　**コード例**  
　　_col1, col2, col3 = st.columns(3)_  
　　_col1.write_("コラム1")  
　　_col2.write_("コラム2")  
　　_col3.write_("コラム3")  

　**③　st.expander()**  
　　詳細を折りたたんで表示できます。  

　**コード例**  
　　_with st.expander_("詳細を表示"):  
　　_st.write_("ここに詳細情報が表示されます。")  

<a id="anchor6"></a>
## 6. ステータス表示コンポーネント
### ・主なウィジェット  
　**①　st.progress()**  
　　進捗バーを表示します。 

　**コード例**  
  　　import time

　　　progress = st.progress(0)  
　　　for i in range(100):  
　　　time.sleep(0.05)  
　　　progress.progress(i + 1)  
　　　st.success("完了しました！")   

　**②　st.spinner()**  
　　処理中のスピナーを表示します。  

　**コード例**  
　　with st.spinner("データ処理中..."):  
　　time.sleep(2)  
　　st.success("処理が完了しました！")  

　**③　st.error(), st.warning(), st.info(), st.success()**  
　　メッセージを種類ごとに表示できます。  

　**コード例**  
　　st.info("情報メッセージ")  
　　st.warning("注意メッセージ")  
　　st.error("エラーメッセージ")  
　　st.success("成功メッセージ！")  

<a id="anchor7"></a>
## 7. まとめ  
　　  これらウイジェットは、UIの部品となるものです。  
　　このようにStreamlitを使いこなすことで簡単にWebサイトを作ることができます。  
| コンポーネント分類 | 主な関数 | 用途 |
| ---- | ---- | ---- |
| テキスト表示 | st.title, st.markdown, st.header | テキストやタイトルを表示 |
| データ表示 | st.dataframe, st.table, st.chart | データの可視化 |
| 入力ウィジェット | st.text_input, st.slider, st.selectbox | ユーザー入力を受け取る |
| レイアウト | st.sidebar, st.columns, st.expander | ページ構成を整理 |
| ステータス表示 | st.progress, st.spinner, st.success | 状態や進捗を可視化 |

　　**これらはほんの一部ですから、他のウィジェットも調べて使いこなせるように頑張りましょう！**
