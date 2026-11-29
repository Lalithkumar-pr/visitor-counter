\# Performance and Evaluation Results



\## 1. Test Environment



| Component | Specification |

|---|---|

| CPU | 12th Gen Intel Core i5-12450H |

| RAM | 16 GB (15.7 GB detected) |

| GPU | NVIDIA GeForce RTX 3050 Laptop GPU |

| Operating System | Windows 11 |

| Inference provider | ONNX Runtime CPUExecutionProvider |

| Configured inference threads | 4 |



The GPU was not used for inference. All reported benchmarks were run using CPU inference.



\## 2. Baseline vs Final Configuration



Both runs used the same input video: `record\_20250620\_190324.mp4` (1,502 frames, approximately 60 seconds).



| Metric | Original Baseline | Final Configuration |

|---|---:|---:|

| Processing FPS | 7.11 | 19.86 |

| Speed relative to baseline | 1.00× | 2.79× |

| Real-time factor | 0.28× | 0.79× |

| Frames read | 1,502 | 1,502 |

| Frames processed | 1,502 | 1,502 |

| Latency p50 | 7,747.2 ms | 2,829.3 ms |

| Latency p95 | 8,110.4 ms | 3,025.0 ms |

| Maximum latency | 10,740.4 ms | 3,090.2 ms |

| Average CPU cores used | 7.57 | 5.15 |

| Peak memory | 911 MB | 914 MB |

| Unique visitors | 3 | 3 |

| Events | 6 | 6 |

| Baseline events matched | — | 6/6 |

| Output validation | PASS | PASS |



The final run processed the same number of frames and reproduced all six baseline events. Peak memory remained approximately the same.



\## 3. Repeated Benchmark Runs



Three independent runs were performed with the final four-thread configuration on the same input video.



| Run | FPS |

|---|---:|

| 1 | 21.15 |

| 2 | 15.59 |

| 3 | 19.86 |

| \*\*Average\*\* | \*\*18.87\*\* |

| \*\*Median\*\* | \*\*19.86\*\* |



All three runs passed output validation and matched all six baseline events.



The submitted `sample\_output/scorecard.json` corresponds to Run 3, at 19.86 FPS.



\## 4. Additional Video Tests



The final configuration was also tested on other supplied videos.



| Input video | Frames | FPS | Visitors | Events | Output validation |

|---|---:|---:|---:|---:|---|

| `record\_20250620\_183903.mp4` | 1,502 | 20.89 | 6 | 12 | PASS |

| `record\_20250620\_191230.mp4` | 1,502 | 8.73 | 2 | 4 | PASS |

| `video\_sample1.mp4` | 240 | 21.37 | 6 | 12 | PASS |



Performance varies between videos. The 240-frame sample is shorter and is not directly comparable to the 1,502-frame tests. The 191230 video was notably slower, so the 19–21 FPS results should not be interpreted as a guarantee for every input.



\## 5. Reliability Test



A termination/recovery test was run using:



`python eval.py --source data/record\_20250620\_190324.mp4 --config config.json --out out\_killtest --kill-after 10`



The evaluator reported that the process was killed after a database write, checked the output, and reran into the same output directory. The completed rerun passed validation with six events and three visitors.



This test provides evidence of recovery behavior, but it does not establish crash safety for every possible termination point.



\## 6. Optimisations Applied



\- Reused the ONNX Runtime detector session instead of creating a new inference session for every detection call.

\- Configured ONNX Runtime and OpenCV to use four CPU threads.

\- Retained the existing face detector and recognition models.

\- Retained `detection\_frame\_skip = 2` after testing a higher skip value caused event mismatches.

\- Added stage-level profiling for detection, alignment, quality assessment, embedding generation, and matching.



\## 7. Final Configuration



The submitted `config.json` uses:



| Setting | Value |

|---|---:|

| `num\_threads` | 4 |

| `detection\_frame\_skip` | 2 |

| `det\_input\_size` | 640 |

| `det\_conf` | 0.5 |

| `min\_face\_px` | 32 |

| `track\_max\_age\_s` | 1.0 |

| `exit\_grace\_s` | 2.0 |

| `registration\_min\_quality` | 0.5 |

| `match\_threshold` | 0.4 |



\## 8. Limitations



\- The tested videos are a limited sample and do not establish performance on all unseen videos or RTSP streams.

\- Processing speed varies with video content and face-detection workload.

\- The measured processing rate on the main benchmark was below its source frame rate, so it did not achieve full real-time throughput.

\- Matching the baseline events and passing output validation demonstrate consistency with the baseline, not perfect face detection or visitor-counting accuracy on all footage.
