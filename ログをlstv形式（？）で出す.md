## コード側
middleware.LoggerWithConfig(middleware.LoggerConfig{
Format: "{ラベル名}:{変数名}\t ... "
Output: io.Create()で生成されたファイル
});

## 分析例
cut -f{フィールド番号} access_log_lstv |sort|uniq -c|sort -r