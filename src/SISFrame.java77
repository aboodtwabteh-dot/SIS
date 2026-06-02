import javax.swing.*;
import java.awt.event.*;
import java.util.ArrayList;

// Class 1
class Student {

    private int id;
    private String name;
    private String major;

    public Student(int id, String name, String major) {
        this.id = id;
        this.name = name;
        this.major = major;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getMajor() {
        return major;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setMajor(String major) {
        this.major = major;
    }
}

// Class 2
class StudentManager {

    ArrayList<Student> students = new ArrayList<>();

    public void addStudent(Student s) {
        students.add(s);
    }

    public Student searchStudent(int id) {

        for (Student s : students) {

            if (s.getId() == id) {
                return s;
            }
        }

        return null;
    }

    public boolean deleteStudent(int id) {

        Student s = searchStudent(id);

        if (s != null) {
            students.remove(s);
            return true;
        }

        return false;
    }
}

// Class 3
public class SISFrame extends JFrame {

    StudentManager manager = new StudentManager();

    JLabel lblId = new JLabel("Student ID");
    JLabel lblName = new JLabel("Name");
    JLabel lblMajor = new JLabel("Major");

    JTextField txtId = new JTextField();
    JTextField txtName = new JTextField();
    JTextField txtMajor = new JTextField();

    JButton btnAdd = new JButton("Add");
    JButton btnSearch = new JButton("Search");
    JButton btnDelete = new JButton("Delete");

    JTextArea result = new JTextArea();

    public SISFrame() {

        setTitle("Student Information System");
        setSize(500, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(null);

        lblId.setBounds(20, 20, 100, 25);
        txtId.setBounds(120, 20, 150, 25);

        lblName.setBounds(20, 60, 100, 25);
        txtName.setBounds(120, 60, 150, 25);

        lblMajor.setBounds(20, 100, 100, 25);
        txtMajor.setBounds(120, 100, 150, 25);

        btnAdd.setBounds(20, 150, 100, 30);
        btnSearch.setBounds(140, 150, 100, 30);
        btnDelete.setBounds(260, 150, 100, 30);

        result.setBounds(20, 200, 430, 120);

        add(lblId);
        add(txtId);

        add(lblName);
        add(txtName);

        add(lblMajor);
        add(txtMajor);

        add(btnAdd);
        add(btnSearch);
        add(btnDelete);

        add(result);

        // Add Event
        btnAdd.addActionListener(new ActionListener() {

            @Override
            public void actionPerformed(ActionEvent e) {

                try {

                    int id = Integer.parseInt(txtId.getText());
                    String name = txtName.getText();
                    String major = txtMajor.getText();

                    Student student =
                            new Student(id, name, major);

                    manager.addStudent(student);

                    result.setText("Student Added Successfully");

                } catch (Exception ex) {

                    result.setText("Invalid Input");

                }
            }
        });

        // Search Event
        btnSearch.addActionListener(new ActionListener() {

            @Override
            public void actionPerformed(ActionEvent e) {

                try {

                    int id = Integer.parseInt(txtId.getText());

                    Student s =
                            manager.searchStudent(id);

                    if (s != null) {

                        result.setText(
                                "Student Found\n\n"
                                + "ID: " + s.getId()
                                + "\nName: " + s.getName()
                                + "\nMajor: " + s.getMajor());

                    } else {

                        result.setText("Student Not Found");

                    }

                } catch (Exception ex) {

                    result.setText("Invalid ID");

                }
            }
        });

        // Delete Event
        btnDelete.addActionListener(new ActionListener() {

            @Override
            public void actionPerformed(ActionEvent e) {

                try {

                    int id = Integer.parseInt(txtId.getText());

                    boolean deleted =
                            manager.deleteStudent(id);

                    if (deleted) {

                        result.setText("Student Deleted");

                    } else {

                        result.setText("Student Not Found");

                    }

                } catch (Exception ex) {

                    result.setText("Invalid ID");

                }
            }
        });

        setVisible(true);
    }

    public static void main(String[] args) {

        new SISFrame();

    }
}