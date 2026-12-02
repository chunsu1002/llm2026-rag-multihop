# LLM講座2 2026 最終課題コンペ：検索・推論コードと学習コード

最終スコア 0.80897（LB 4 位、提出締め切り時点）の構成です。すべて Google Colab 上で実行したノートブックで、出力（セルの実行結果）は削除しています。データ・質問・学習済みの重みは含みません。

## 最終構成のモデル（Hugging Face）

| 役割 | リポジトリ | revision |
|---|---|---|
| 回答生成モデル | chunsu1002/qwen3.5-0.8b-rag-gsft2b | bdf6d163 |
| クエリ生成モデル | chunsu1002/qwen3.5-0.8b-rag-qgen5 | 568f528b |
| リランカー | chunsu1002/ruri-v3-reranker-310m-rag-rr001w | 5713d9e1 |

元のモデル: Qwen/Qwen3.5-0.8B（2fc0636）、cl-nagoya/ruri-v3-reranker-310m。埋め込みモデル（ruri-v3-310m・bge-m3・Qwen3-Embedding-0.6B）は配布インデックスをそのまま使用。

## フォルダ構成

| フォルダ | ノートブック | 内容 |
|---|---|---|
| inference | rag_baseline_run049.ipynb | 提出に使った検索・推論コード（配布コードの検索部分・プロンプト・生成パラメータを変更）。ハイブリッド検索 → クエリ生成モデル → 2 回目の検索 → 再度のリランキング → 回答生成 |
| reranker | rr_train_v1.ipynb | リランカーの全パラメータ追加学習（rr001） |
| | rr_train_v2.ipynb | 元の重みとの線形補間 α 0.5（rr001w） |
| query_generator | qgen3_all_v1.ipynb | クエリ生成モデルの学習データ作成と学習（JEMHopQA＋規則ベースの合成マルチホップ質問、qgen3） |
| | qgen5_all_v1.ipynb | 合成マルチホップ質問を加えて qgen3 から続けて学習（qgen5） |
| synthetic_data | qwriter_probe_v2.ipynb | 質問生成モデル（auto-wiki-qa で SFT）の学習と試験 |
| | qwriter_mass_v2.ipynb | 質問生成モデルによる合成マルチホップ質問の作成（ラウンドトリップ整合性チェックを含む） |
| | mass_grpo_data_v3.ipynb・mass_first_v1.ipynb | 合成マルチホップ質問の 1 回目の検索 |
| | gsft_data_v1.ipynb | 本番と同じ処理で資料を付けた回答生成モデルの学習データ（2,694 件） |
| | yn_probe_v2.ipynb | 根拠つき YES/NO 質問の作成 |
| answer_generator | sft_data_v3.ipynb・sft_train_v3c.ipynb | 最初の SFT（sft003c） |
| | eval_data_v1.ipynb・gen_samples_v1.ipynb・grpo_train_v5.ipynb・cand_eval_v4.ipynb | GRPO（grpo5）と元のモデルとの線形補間（grpo5-s0112-a050） |
| | gen_samples_v2.ipynb・grpo_train_v6.ipynb・cand_eval_v5.ipynb | YES/NO を加えた GRPO と補間（grpo6-s0028-a050） |
| | gsft2b_t4_v2.ipynb | 最終の SFT（gsft2b。grpo6-s0028-a050 から LoRA で学習） |

## 学習の流れ

- 回答生成モデル: Qwen3.5-0.8B → sft003c → grpo5（112 ステップ）＋補間 → grpo6（28 ステップ）＋補間 → gsft2b（最終）
- クエリ生成モデル: Qwen3.5-0.8B → qgen3 → qgen5（最終）
- リランカー: ruri-v3-reranker-310m → rr001 → rr001w（最終）

## 実行環境

Google Colab（T4・L4・A100。終盤はほぼ T4）、transformers＋peft（学習ループ・再開・マージは自作）、vLLM v0.26.0。Hugging Face のトークンは Colab のシークレット（`HF_READ_TOKEN`・`HF_WRITE_TOKEN` など）から読みます。作業ファイルは Google ドライブの `LLM講座最終コンペ_work` に置く前提です。

## 使用データ

運営の「使用可能データセット一覧」のデータ（JEMHopQA・JSQuAD・auto-wiki-qa・NIILC など）、配布コーパス、Qwen3.5-0.8B の派生モデルで作った合成データのみ。質問（推論用データ）は閲覧・解析していません。
