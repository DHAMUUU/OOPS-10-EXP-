# OOPS-10-EXP-

CODE:  

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class StudentRegister {
    public static void main(String[] args) {
        new RegisterFrame();
    }
}

class RegisterFrame extends JFrame implements ActionListener {
    JTextField nameField;
    JRadioButton male, female;
    JCheckBox apple, samsung, redmi, oneplus;
    JComboBox<String> colorBox;
    JButton save;

    RegisterFrame() {
        setTitle("Register");
        setLayout(new GridLayout(6, 2, 5, 5));
        setSize(300, 250);

        
        add(new JLabel("Name:"));
        nameField = new JTextField();
        add(nameField);
        add(new JLabel("Gender:"));
        JPanel gPanel = new JPanel();
        male = new JRadioButton("Male");
        female = new JRadioButton("Female");
        ButtonGroup bg = new ButtonGroup();
        bg.add(male); bg.add(female);
        gPanel.add(male); gPanel.add(female);
        add(gPanel);
        add(new JLabel("Model:"));
        JPanel mPanel = new JPanel();
        apple = new JCheckBox("Apple");
        samsung = new JCheckBox("Samsung");
        redmi = new JCheckBox("Redmi");
        oneplus = new JCheckBox("OnePlus");
        mPanel.add(apple); mPanel.add(samsung);
        mPanel.add(redmi); mPanel.add(oneplus);
        add(mPanel);

      
        add(new JLabel("Color:"));
        colorBox = new JComboBox<>(new String[]{"Red", "Blue", "Yellow"});
        add(colorBox);

        
        add(new JLabel());
        save = new JButton("Save");
        add(save);
        save.addActionListener(this);

        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setVisible(true);
    }

    public void actionPerformed(ActionEvent e) {
        String name = nameField.getText();
        String gender = male.isSelected() ? "Male" : (female.isSelected() ? "Female" : "N/A");

        StringBuilder models = new StringBuilder();
        if (apple.isSelected()) models.append("Apple ");
        if (samsung.isSelected()) models.append("Samsung ");
        if (redmi.isSelected()) models.append("Redmi ");
        if (oneplus.isSelected()) models.append("OnePlus ");

        String color = (String) colorBox.getSelectedItem();
        new DisplayFrame(name, gender, models.toString(), color);
    }
}

class DisplayFrame extends JFrame {
    DisplayFrame(String name, String gender, String models, String color) {
        setTitle("Display");
        setLayout(new GridLayout(4, 1, 5, 5));
        setSize(250, 200);

        add(new JLabel("Name: " + name));
        add(new JLabel("Gender: " + gender));
        add(new JLabel("Model: " + models));
        add(new JLabel("Color: " + color));

        setVisible(true);
    }
}
