import java.awt.BorderLayout;
import java.awt.Color;
import java.io.FileWriter;
import java.io.IOException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Random;

import javax.swing.JFrame;
import javax.swing.JMenu;
import javax.swing.JMenuBar;
import javax.swing.JMenuItem;
import javax.swing.JOptionPane;
import javax.swing.JScrollPane;
import javax.swing.JTextArea;
import javax.swing.SwingUtilities;

/**
 * MenuApp
 *
 * A simple Swing application with a top menu bar containing four options:
 *   1. Print the current date/time into a text box.
 *   2. Write the text box contents to "log.txt".
 *   3. Change the frame background to a random green hue (fixed per run).
 *   4. Exit the program.
 */
public class MenuApp extends JFrame {

    private final JTextArea textArea;

    // The random green hue chosen once per execution, reused every time
    // option 3 is selected during this run.
    private final Color randomGreenHue;

    public MenuApp() {
        super("Menu App");

        // Pick one random green hue for the whole run.
        randomGreenHue = generateRandomGreenHue();

        // --- Text area / output box ---
        textArea = new JTextArea();
        textArea.setLineWrap(true);
        textArea.setWrapStyleWord(true);
        JScrollPane scrollPane = new JScrollPane(textArea);
        scrollPane.getViewport().setOpaque(false);

        // --- Menu bar ---
        JMenuBar menuBar = new JMenuBar();
        JMenu menu = new JMenu("Options");

        JMenuItem dateTimeItem = new JMenuItem("1. Show Date/Time");
        JMenuItem saveLogItem = new JMenuItem("2. Save to log.txt");
        JMenuItem colorItem = new JMenuItem("3. Change Background (Green Hue)");
        JMenuItem exitItem = new JMenuItem("4. Exit");

        dateTimeItem.addActionListener(e -> showDateTime());
        saveLogItem.addActionListener(e -> saveToLogFile());
        colorItem.addActionListener(e -> changeBackgroundColor());
        exitItem.addActionListener(e -> exitProgram());

        menu.add(dateTimeItem);
        menu.add(saveLogItem);
        menu.add(colorItem);
        menu.add(exitItem);

        menuBar.add(menu);
        setJMenuBar(menuBar);

        setLayout(new BorderLayout());
        add(scrollPane, BorderLayout.CENTER);

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(500, 350);
        setLocationRelativeTo(null);
    }

    /** Option 1: print the current date and time into the text box. */
    private void showDateTime() {
        SimpleDateFormat formatter = new SimpleDateFormat("EEEE, MMMM d, yyyy 'at' h:mm:ss a");
        String formatted = formatter.format(new Date());
        textArea.append(formatted + System.lineSeparator());
    }

    /** Option 2: write the text box contents to log.txt. */
    private void saveToLogFile() {
        try (FileWriter writer = new FileWriter("log.txt")) {
            writer.write(textArea.getText());
            JOptionPane.showMessageDialog(this,
                    "Text box contents written to log.txt",
                    "Saved",
                    JOptionPane.INFORMATION_MESSAGE);
        } catch (IOException ex) {
            JOptionPane.showMessageDialog(this,
                    "Could not write to log.txt: " + ex.getMessage(),
                    "Error",
                    JOptionPane.ERROR_MESSAGE);
        }
    }

    /** Option 3: change the background to the run's random green hue. */
    private void changeBackgroundColor() {
        getContentPane().setBackground(randomGreenHue);
        // The text area and its scroll pane paint opaquely over the content
        // pane, so they need the color applied directly to actually show it.
        textArea.setBackground(randomGreenHue);
        repaint();
    }

    /** Option 4: exit the program. */
    private void exitProgram() {
        System.exit(0);
    }

    /**
     * Generates a random color that is a hue of green: fixed high green
     * channel, random (and correlated/low) red and blue channels so the
     * result always reads as "a green", just a different shade each run.
     */
    private Color generateRandomGreenHue() {
        Random random = new Random();
        int green = 150 + random.nextInt(106);   // 150-255: always strongly green
        int red = random.nextInt(100);           // 0-99: keep red low
        int blue = random.nextInt(100);           // 0-99: keep blue low
        return new Color(red, green, blue);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            MenuApp app = new MenuApp();
            app.setVisible(true);
        });
    }
}

