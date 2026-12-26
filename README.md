# remotion-videonpx -y create-video@latest video --template blank
cd video
npm install -g @anthropic-ai/claude-code
cat << 'EOF' > CLAUDE.md
- Videoları Remotion (React/TSX) ile 30 FPS olarak kodla.
- Boyutlar: Reels/Shorts 1080x1920 (9:16), YouTube 1920x1080 (16:9), Post 1080x1080 (1:1).
- Geçişlerde spring animasyonları, dinamik altyazı senkronu ve ses efektleri kullan.
EOF
