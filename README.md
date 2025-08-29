# Anything4U
Lyrics for anything4u by LANY


import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.Random;
import javax.imageio.ImageIO;
import javax.swing.*;

public class Anything4ULyricsSync extends JFrame {
    private JLabel lyricLabel;
    private BufferedImage backgroundImage;
    private Random random = new Random();
    private String currentLyric = "";

    private static class LyricLine {
        String text;
        int duration;
        LyricLine(String t, int d) {
            text = t; duration = d;
        }
    }

    private static final LyricLine[] LYRICS = {
        new LyricLine("If you say you wanna leave this town tonight", 4),
        new LyricLine("Then let's do it", 2),
        new LyricLine("If we're halfway there, and then you change your mind", 4),
        new LyricLine("There's nothin' to it", 2),
        new LyricLine("If it takes the rest of my whole life to prove it", 4),
        new LyricLine("I'll catch a flight, go to the moon", 4),
        new LyricLine("Lay on the floor of your living room", 3),
        new LyricLine("And talk about the things that make you cry", 3),
        new LyricLine("I'll never walk into another bar", 5),
        new LyricLine("I'll burn these tattoos off my arms", 3),
        new LyricLine("I'll go to hell and back if I have to", 3),
        new LyricLine("I'll do anything for you", 3),
    };

    private int lyricIndex = 0;

    public Anything4ULyricsSync() {
        
        setTitle("Anything 4 U - Lyrics Sync");
        setSize(1000, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        try {
            backgroundImage = ImageIO.read(new File("c:\\Screenshot 2025-08-29 150929.png"));
        } catch (Exception e) {
            System.out.println("Background image not found!");
        }

        // Background panel
        JPanel bgPanel = new JPanel() {
            @Override
            protected void paintComponent(Graphics g) {
                super.paintComponent(g);
                Graphics2D g2d = (Graphics2D) g;

                // Draw background
                if (backgroundImage != null) {
                    g2d.drawImage(backgroundImage, 0, 0, getWidth(), getHeight(), null);
                } else {
                    g2d.setColor(Color.BLACK);
                    g2d.fillRect(0, 0, getWidth(), getHeight());
                }

                // Draw stars
                g2d.setColor(Color.WHITE);
                for (int i = 0; i < 40; i++) {
                    int x = random.nextInt(getWidth());
                    int y = random.nextInt(getHeight());
                    g2d.fillRect(x, y, 2, 2);
                }
            }
        };
        bgPanel.setBounds(0, 0, 1000, 600);

        // Overlay panel for lyrics
        JPanel overlay = new JPanel(new GridBagLayout());
        overlay.setOpaque(false);
        overlay.setBounds(0, 0, 1000, 600);

        lyricLabel = new JLabel("", SwingConstants.CENTER);
        lyricLabel.setFont(new Font("SansSerif", Font.BOLD, 36));
        lyricLabel.setForeground(Color.WHITE);

        GridBagConstraints gbc = new GridBagConstraints();
        overlay.add(lyricLabel, gbc);

        // LayeredPane
        JLayeredPane layeredPane = new JLayeredPane();
        layeredPane.setPreferredSize(new Dimension(1000, 600));
        layeredPane.add(bgPanel, JLayeredPane.DEFAULT_LAYER);
        layeredPane.add(overlay, JLayeredPane.PALETTE_LAYER);

        add(layeredPane);

        showNextLyric();

        // Refresh stars animation every 500ms
        new Timer(500, e -> bgPanel.repaint()).start();
    }

    private void showNextLyric() {
        if (lyricIndex >= LYRICS.length) return;

        LyricLine line = LYRICS[lyricIndex];
        lyricIndex++;

        new Thread(() -> {
            try {
                SwingUtilities.invokeLater(() -> lyricLabel.setText(""));
                int delay = (line.duration * 1000) / line.text.length();
                for (int i = 0; i < line.text.length(); i++) {
                    String sub = line.text.substring(0, i + 1);
                    SwingUtilities.invokeLater(() -> lyricLabel.setText(sub));
                    Thread.sleep(delay);
                }

                Thread.sleep(500);
                showNextLyric();
            } catch (InterruptedException ignored) {}
        }).start();
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            new Anything4ULyricsSync().setVisible(true);
        });
    }
}
 
