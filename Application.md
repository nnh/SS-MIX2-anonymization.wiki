## [SSCopy](https://github.com/nnh/SS-MIX2-anonymization/tree/master/SSCopy)
* SS-MIX2匿名化コピーツール
* 指定のSS-MIXストレージから指定取り込み日数分をコピーする。
* 患者IDをハッシュ化（SHA1、ソルト、ストレッチング）する。
* PIDセグメントからハッシュ化した患者ID、生年月日、性別以外を削除してコピーする。
* 生年月日をランダムで-15～+15移動し、検査日も同じ日数移動する。
* 画面上でデータ種別、患者ID（改行で複数指定可）、ソルト値、ストレッチング回数を指定する。  
![sscopy](https://user-images.githubusercontent.com/6983046/28152346-dea5f596-67da-11e7-87fd-d058e3cf7704.png)