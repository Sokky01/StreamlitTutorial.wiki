# Streamlitチュートリアル説明資料

## 目次  
　1.　Streamlitとは？  
　2.　テキスト表示コンポーネント  
　3.　データ表示コンポーネント  
　4.　入力ウィジェット（インタラクティブコンポーネント）  
　5.　レイアウトコンポーネント  
　6.　ステータス表示コンポーネント  
　7.　まとめ

## 1. Stramlitとは？  
**Pythonで簡単にWebアプリケーションを構築できるオープンソースフレームワーク**です。  
バックエンドの詳しい知識がなくても、少ないコード量で、データの可視化や双方向性のあるUIを作成できます。
## 2. テキスト表示コンポーネント
### ・主なウィジェット  
　**①　st.title()**  
　　タイトルを表示します。 

　**コード例**  
  　　_import streamlit as st_  
  　　_st.title_("Hello World!")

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


