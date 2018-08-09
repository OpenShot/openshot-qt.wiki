The following errors have been collected anonymously from OpenShot 2.4.2 error tracking, and sorted from highest frequency to lowest frequency. Any errors which are already fixed, contain the text [FIXED]. NOTE: Some of these errors are related, since they represent different parts of the same error stack.

## Python Errors (openshot-qt)
```
LOCATION	ERROR COUNT
[FIXED] conversion.py:63	2707
[FIXED] timeline_webview.py:2455	2067
__startup__.py:14	1633
Console.py:26	1633
app.py:160	1603
main_window.py:2303	1438
main_window.py:259	1188
main_window.py:242	1157
json_data.py:148	843
project_data.py:704	729
main_window.py:564	729
json_data.py:143	484
timeline_webview.py:2457	476
json_data.py:144	359
main_window.py:249	285
export.py:756	190
openshot.py:2810	187
query.py:110	182
timeline_webview.py:2545	170
title_editor.py:581	164
query.py:135	161
timeline_webview.py:2591	155
query.py:162	151
timeline_webview.py:2525	147
main_window.py:636	128
settings.py:118	114
main_window.py:2323	113
json_data.py:134	107
json_data.py:126	107
project_data.py:254	107
project_data.py:309	104
properties_tableview.py:612	101
export.py:125	99
main_window.py:299	95
genericpath.py:19	91
json/__init__.py:354	81
decoder.py:339	79
app.py:159	68
```

## C++ Errors (libopenshot)
```
LOCATION	ERROR COUNT
openshot::Timeline::add_layer::shared_ptr::Frame::Clip	3699
openshot::Timeline::apply_effects::shared_ptr::Frame	2486
openshot::Timeline::GetFrame	2162
openshot::Mask::GetFrame::shared_ptr::Frame	1053
openshot::Timeline::add_layer	787
openshot::Timeline::apply_effects	552
openshot::VideoCacheThread::run	509
openshot::CrashHandler::abortHandler	442
openshot::PlayerPrivate::run	385
openshot::PlayerPrivate::getFrame	311
openshot::Clip::GetFrame	273
openshot::FFmpegReader::GetAVFrame	179
openshot::FFmpegReader::GetFrame	177
openshot::CrashHandler::printStackTrace	168
openshot::Clip::apply_effects::shared_ptr::Frame	160
openshot::Wave::GetFrame::shared_ptr::Frame	159
openshot::FFmpegReader::ReadStream	158
openshot::Timeline::update_open_clips	148
openshot::Clip::Open	147
openshot::FrameMapper::Open	147
openshot::Timeline::find_intersecting_clips	147
openshot::FFmpegReader::Open	146
openshot::SafeTimeSliceThread::run	133
openshot::FFmpegReader::CheckWorkingFrames	124
openshot::AudioReaderSource::GetMoreSamplesFromReader	117
openshot::Keyframe::SetJsonValue::Json::Value	89
```