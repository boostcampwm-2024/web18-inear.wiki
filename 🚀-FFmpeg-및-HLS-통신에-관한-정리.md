## HLS 기반 라이브 플레이리스트 실행에 관한 정리

File extension에 관한 정리

- `.m3u8`: Segmented file에 관한 정보를 가지고 있는 인덱스 파일의 extension. 주요 내용으로는 다음과 같다
    - 각 `.ts` 파일의 URL → m3u8을 클라이언트가 읽고 ts 파일에 관한 요청을 진행함으로 해당 내용은 필수적!!!
    - 영상 품질/해상도 정보
    - 대역폭 정보
- `.ts`: 나누어진 content를 각자 저장하는 파일
    - 보통 몇 초 단위로 분할됨(일반적으로 5-10초)
    - 독립적으로 재생 가능
    - 네트워크 상태에 따라 다른 품질의 조각으로 전환 가능
    - 버퍼링 없이 끊김 없는 재생 가능

Express에서 필요한 패키지 정리

```
yarn install fluent-ffmpeg @ffmpeg-installer/ffmpeg
yarn install hls-server
```

### 인덱스 파일과 ts 파일 generation 순서

`ffmpeg`라는 라이브러리를 기반으로 HLS 형식으로 변환 및 index file 생성을 지원. `ffmpeg` 역할: 

- 원본 비디오/오디오를 HLS 포맷으로 변환
- .ts 세그먼트 파일들로 분할
- .m3u8 재생목록 파일 생성
- 필요시 컨텐츠 암호화

# HLS 테스트 진행

테스트 진행 목적

- 서버에서 저장한 음원 파일을 HLS 양식에 맞게 encryption을 진행하고 범위에 맞는 segmentation을 진행하는지 확인하기 위해
- 클라이언트에서 요청시에 서버가 반환을 문제 없이 하는지 확인하기 위해

## FFmpeg 코드 : 포맷 변환 및 파일 분할 작업 진행

`FfmpegService`

```jsx
async convertToHLS(inputPath: string, outputPath: string): Promise<void> {
  return new Promise((resolve, reject) => {
    ffmpeg(inputPath, { timeout: 432000 })
      .addOptions([
        '-c:a aac',
        '-b:a 128k',
        '-hls_time 10',
        '-hls_list_size 0',
        '-f hls',
      ])
      .output(outputPath)
      .on('progress', (progress) => {
        console.log('Processing: ', progress.percent, '% done');
      })
      .on('start', (commandLine) => {
        console.log('FFmpeg command:', commandLine);
      })
      .on('stderr', (stderrLine) => {
        console.log('FFmpeg stderr:', stderrLine);
      })
      .on('end', () => {
        console.log('Processing finished successfully');
        resolve();
      })
      .on('error', (err, stdout, stderr) => {
        console.error('FFmpeg Error:', err);
        console.error('FFmpeg stdout:', stdout);
        console.error('FFmpeg stderr:', stderr);
        reject(err);
      })
      .run();
  });
}
```

- `-c:a aac` : audio codec AAC로 설정
- `-b:a 128k`: bit rate를 128k로 설정
- `-hls_time 10`: hls segment duration을 10초로 설정
- `-hls_list_size 0`: maximum number of playlist entries를 설정 (0은 리밋이 없다는 뜻)
- `-f hls`: 아웃

### 출력되는 `m3u8` 파일 형식 분석

```
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:10
#EXT-X-MEDIA-SEQUENCE:0
#EXTINF:10.008778,
output0.ts
#EXTINF:10.008778,
output1.ts
#EXTINF:9.985556,
output2.ts
#EXTINF:10.008778,
output3.ts
#EXTINF:10.008778,
output4.ts
#EXTINF:9.985556,
output5.ts
#EXTINF:10.008778,
output6.ts
#EXTINF:10.008778,
output7.ts
#EXTINF:9.985556,
output8.ts
#EXTINF:8.061011,
output9.ts
#EXT-X-ENDLIST
```

- **`EXTM3U`**: extended m3u file임을 나타냄
- **`EXT-X-VERSION`**: 플레이리스트 파일의 compatibility version을 알려줌
- **`EXT-X-TARGETDURATION`**: 각 미디어 파일의 duration 지정
- **`EXT-X-MEDIA-SEQUENCE`**:
    - 첫 segment의 sequence number 표시
    - VOD는 0으로 표시
- **`#EXT-X-ENDLIST`: 플레이리스트 종료를 나타냄**

생성된 파일 format: 

![image](https://github.com/user-attachments/assets/ff9e7829-deb2-4d8e-b047-b4398c5ffb00)

## 오디오 변환 요청 처리에 관한 라우팅

`audio.controller.ts`

```tsx
@Controller('audio')
export class AudioController {
  constructor(private readonly ffmpegService: FfmpegService) {}

  @Get('convert')
  async convertAudio() {
    const inputPath = join(process.cwd(), '/music', 'Balance.mp3');
    const outputPath = join(process.cwd(), '/music/convert', 'output.m3u8');

    try {
      await this.ffmpegService.convertToHLS(inputPath, outputPath);
      return { message: 'Conversion successful' };
    } catch (error) {
      throw new Error(`Conversion failed: ${error.message}`);
    }
  }
}
```

`GET http://localhost:3000/audio/convert` 에 관한 요청 처리를 매핑을 해주고 `ffmpegService.convertToHLS`를 기반으로 서버에서 저장한 노래를 encryption 실행

## client에서 해당 static file에 관한 요청시에 서버에 static file 매핑

클라이언트 쪽 코드:

```html
<!doctype html>
<html>
  <head>
    <title>HLS Audio Player</title>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
    <style>
      .player-container {
        max-width: 300px;
        margin: 20px auto;
      }
    </style>
  </head>
  <body>
    <div class="player-container">
      <audio id="audio" controls></audio>
    </div>

    <script>
      const audio = document.getElementById('audio');
      const audioSrc = 'http://localhost:3000/music/convert/output.m3u8';

      if (Hls.isSupported()) {
        const hls = new Hls();
        hls.loadSource(audioSrc);
        hls.attachMedia(audio);
      }
    </script>
  </body>
</html>
```

서버쪽 `main.ts`에서 요청에 관한 매핑 진행

```tsx
app.useStaticAssets(join(__dirname, '..', 'music', 'convert'), {
  prefix: '/music/convert', // This will be the URL path prefix
});
```

- `audioSrc`에 저장되어있는 URL을 기반으로 요청이 들어올 시에 서버에서 static file을 찾고 반환할 수 있도록 매핑을 진행