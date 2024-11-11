### ffmpeg 코드 진행시 에러처리: `stderr`로 catch 진행

```jsx
ffmpeg('Balance.mp3', { timeout: 432000 })
  .addOptions([
    '-c:a aac',
    '-b:a 128k',
    '-hls_time 10',
    '-hls_list_size 0',
    '-f hls'
  ])
  .output('music/output.m3u8')
  .on('progress', (progress) => {
    console.log('Processing: ', progress.percent, '% done');
  })
  .on('start', (commandLine) => {
    console.log('FFmpeg command:', commandLine);
  })
  .on('error', (err, stdout, stderr) => {
    console.error('FFmpeg Error:', err);
    console.error('FFmpeg stdout:', stdout);
    console.error('FFmpeg stderr:', stderr);
    console.error('Error stack:', err.stack);
  }).run();
```

**js module에서 사용하는 ffmpeg는 해당 CLI에 세팅을 도와주는 역할을 진행할 뿐, 실제 ffmpeg는 터미널 위에서 명령어로 동작을 진행**

그러므로 NodeJS에서 발생되는 에러 메세지(`err`)는 단편적으로 나와서 디테일을 잡아주지를 못함

```
FFmpeg Error: Error: ffmpeg exited with code 1: Conversion failed!
```

Standard output stream에서 발생되는 에러 메세지에 관한 출력을 진행시에는 `stderr`를 캐치하여 메세지를 출력해줘야함

```
FFmpeg stderr: Could not write header for output file #0 (incorrect codec parameters ?): No such file or directory
FFmpeg stderr: Error initializing output stream 0:0 -- 
FFmpeg stderr: [aac @ 0x7fadbd819400] Qavg: nan
FFmpeg stderr: Conversion failed!
```

## err vs stderr 어떻게 다를까?

`err`: 

- Node JS에서 발생시키는 에러 object
- 프로그램 실행 과정에서 발생되는 에러에 관한 정보를 담고 있음
- message, stack trace, error code에 관한 정보가 주로 들어감

`stderr`:

- 프로그램의 실행 과정과는 별개로 standard I/O stream에 관한 정보를 담고 있음