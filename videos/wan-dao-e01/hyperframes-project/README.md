# 萬道之爭 E01 — HyperFrames 專案

重新算圖：先把 `../assets/` 裡的六張角色圖與 `opening.mp4` 複製到本資料夾的 `assets/`，
並以 `ffmpeg -i zhuangzi.jpg -vf hflip zhuangzi_m.jpg`（撒旦同理）做出鏡像圖，再執行：

    npx hyperframes@0.10.63 render -o out.mp4 --fps 24 --quality delivery
