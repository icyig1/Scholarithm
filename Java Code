package application;

import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

import java.util.*;

public class Scholarithm extends Application {

    private final Map<String, Integer> collegeTuitionMap = new HashMap<>();
    private final Map<String, List<Scholarship>> scholarshipMap = new HashMap<>();

    public Scholarithm() {
        // Initialize tuition map
        collegeTuitionMap.put("Harvard", 54000);
        collegeTuitionMap.put("Stanford", 53000);
        collegeTuitionMap.put("MIT", 52000);
        collegeTuitionMap.put("State University", 20000);
        collegeTuitionMap.put("Community College", 5000);
        collegeTuitionMap.put("University of California, Berkeley", 43000);
        collegeTuitionMap.put("Princeton", 47000);
        collegeTuitionMap.put("Yale", 48000);
        collegeTuitionMap.put("University of Chicago", 50000);
        collegeTuitionMap.put("Columbia University", 55000);
        collegeTuitionMap.put("Georgia Institute of Technology", 30000);
        collegeTuitionMap.put("University of Washington", 35000);
        collegeTuitionMap.put("University of Maryland: College Park", 39000);
        collegeTuitionMap.put("Montgomery College", 8000);

        // Initialize scholarship map
        scholarshipMap.put("Harvard", Arrays.asList(
                new Scholarship("Harvard Need-Based Scholarship", 30000, 3, 80000, false, false, false, "March 15, 2025", "http://www.harvard.edu/scholarships"),
                new Scholarship("National Merit Scholarship", 2500, 0, 0, true, false, false, "January 1, 2025", "http://www.nationalmeritscholarships.com"),
                new Scholarship("Harvard Alumni Scholarship", 10000, 0, 0, false, false, false, "April 30, 2025", "http://www.harvard.edu/alumni_scholarship")
        ));
        scholarshipMap.put("Stanford", Arrays.asList(
                new Scholarship("Knight-Hennessy Scholars", 35000, 4, 100000, true, false, false, "November 1, 2025", "http://www.knight-hennessy.stanford.edu"),
                new Scholarship("Pell Grant", 6500, 2, 60000, false, false, false, "Rolling", "http://www.pellgrant.gov"),
                new Scholarship("Veterans Leadership Award", 10000, 0, 0, false, true, false, "May 1, 2025", "http://www.stanford.edu/veterans_award"),
                new Scholarship("Stanford Transfer Scholarship", 15000, 0, 0, false, false, true, "July 15, 2025", "http://www.stanford.edu/transfer_scholarship")
        ));
        scholarshipMap.put("MIT", Arrays.asList(
                new Scholarship("MIT Grants", 40000, 3, 90000, false, false, false, "February 15, 2025", "http://www.mit.edu/grants"),
                new Scholarship("STEM Excellence Scholarship", 5000, 0, 0, true, false, false, "March 1, 2025", "http://www.mit.edu/stem_excellence"),
                new Scholarship("Veteran MIT Scholarship", 20000, 0, 0, false, true, false, "April 30, 2025", "http://www.mit.edu/veteran_scholarship")
        ));
        scholarshipMap.put("State University", Arrays.asList(
                new Scholarship("State Academic Scholarship", 8000, 0, 0, false, false, false, "May 1, 2025", "http://www.state.edu/state_academic_scholarship"),
                new Scholarship("Veteran Access Grant", 7000, 0, 0, false, true, false, "June 1, 2025", "http://www.state.edu/veteran_access"),
                new Scholarship("State University Transfer Scholarship", 10000, 0, 0, false, false, true, "July 15, 2025", "http://www.state.edu/transfer_scholarship")
        ));
        scholarshipMap.put("Community College", Arrays.asList(
                new Scholarship("Local Community Grant", 2000, 2, 50000, false, false, false, "Rolling", "http://www.communitycollege.edu/local_grant"),
                new Scholarship("First-Gen Support Fund", 1500, 0, 0, true, false, false, "Rolling", "http://www.communitycollege.edu/firstgen_support"),
                new Scholarship("Community College Transfer Fund", 3000, 0, 0, false, false, true, "June 30, 2025", "http://www.communitycollege.edu/transfer_fund")
        ));
        scholarshipMap.put("University of California, Berkeley", Arrays.asList(
                new Scholarship("UC Berkeley Need-Based Grant", 25000, 3, 90000, false, false, false, "April 1, 2025", "http://www.berkeley.edu/need_based_grant"),
                new Scholarship("Berkeley Transfer Scholarship", 12000, 0, 0, false, false, true, "May 15, 2025", "http://www.berkeley.edu/transfer_scholarship"),
                new Scholarship("UC Diversity Award", 5000, 0, 0, true, false, false, "February 1, 2025", "http://www.berkeley.edu/diversity_award")
        ));
        scholarshipMap.put("University of Maryland: College Park", Arrays.asList(
                new Scholarship("Maryland Scholars Program", 15000, 3, 85000, false, false, false, "April 30, 2025", "http://www.umd.edu/scholarships"),
                new Scholarship("UMD Transfer Scholarship", 12000, 0, 0, false, false, true, "May 15, 2025", "http://www.umd.edu/transfer_scholarship"),
                new Scholarship("Pell Grant (UMD)", 6500, 2, 60000, false, false, false, "Rolling", "http://www.umd.edu/pell_grant")
        ));
        scholarshipMap.put("Montgomery College", Arrays.asList(
                new Scholarship("Montgomery College Academic Scholarship", 5000, 0, 0, false, false, false, "April 1, 2025", "http://www.montgomerycollege.edu/scholarships"),
                new Scholarship("Montgomery College Transfer Scholarship", 8000, 0, 0, false, false, true, "May 15, 2025", "http://www.montgomerycollege.edu/transfer_scholarship"),
                new Scholarship("Montgomery College First-Generation Grant", 2000, 2, 60000, true, false, false, "Rolling", "http://www.montgomerycollege.edu/firstgen_grant")
        ));
    }

    public static void main(String[] args) {
        launch(args);
    }

    @Override
    public void start(Stage primaryStage) {
        primaryStage.setTitle("Scholarithm");

        Label titleLabel = new Label("Scholarithm");
        titleLabel.setStyle("-fx-font-size: 24px; -fx-font-weight: bold;");

        Label sloganLabel = new Label("We find the funds. You find your future.");
        sloganLabel.setStyle("-fx-font-size: 14px; -fx-font-style: italic;");

        Label collegeLabel = new Label("Enter college name here:");
        TextField collegeInput = new TextField();
        collegeInput.setPromptText("e.g. MIT");

        Label personalLabel = new Label("Enter your household information:");
        TextField householdSizeInput = new TextField();
        householdSizeInput.setPromptText("Household size (e.g. 4)");
        TextField incomeInput = new TextField();
        incomeInput.setPromptText("Annual household income (e.g. 60000)");

        CheckBox internationalCheckbox = new CheckBox("I am an international student");
        CheckBox veteranCheckbox = new CheckBox("I am a U.S. military veteran");
        CheckBox transferCheckbox = new CheckBox("I am a transfer student");

        Button calculateButton = new Button("Calculate Tuition & Find Scholarships");

        Label tuitionLabel = new Label();
        VBox scholarshipsBox = new VBox(5);
        Label totalAidLabel = new Label();
        Label remainingTuitionLabel = new Label();
        Label amountOverLabel = new Label();

        calculateButton.setOnAction(e -> {
            String college = collegeInput.getText().trim();
            Integer tuition = collegeTuitionMap.getOrDefault(college, null);
            List<Scholarship> scholarships = scholarshipMap.getOrDefault(
                    college,
                    Arrays.asList(new Scholarship("FAFSA or general aid", 5000, 0, 0, true, false, false, "Rolling", "http://www.fafsa.ed.gov"))
            );

            int householdSize = parseIntSafe(householdSizeInput.getText(), 1);
            int income = parseIntSafe(incomeInput.getText(), 1000000);
            boolean isInternational = internationalCheckbox.isSelected();
            boolean isVeteran = veteranCheckbox.isSelected();
            boolean isTransfer = transferCheckbox.isSelected();

            if (tuition != null) {
                tuitionLabel.setText("Estimated Tuition: $" + tuition);
            } else {
                tuitionLabel.setText("College not found. Please try another.");
            }

            scholarshipsBox.getChildren().clear();
            int totalAid = 0;
            Set<Scholarship> displayedScholarships = new HashSet<>();

            for (Scholarship s : scholarships) {
                if (s.matchesCriteria(householdSize, income, isInternational, isVeteran, isTransfer)) {
                    appendScholarship(scholarshipsBox, s, displayedScholarships);
                    totalAid += s.getAmount();
                }
            }

            totalAidLabel.setText("Total Financial Aid: $" + totalAid);

            if (tuition != null) {
                int remainingTuition = tuition - totalAid;
                remainingTuitionLabel.setText("Remaining Tuition: $" + (remainingTuition > 0 ? remainingTuition : 0));

                int amountOver = totalAid - tuition;
                if (amountOver > 0) {
                    amountOverLabel.setText("Amount Over: $" + amountOver);
                } else {
                    amountOverLabel.setText("");
                }
            }
        });

        VBox layout = new VBox(10);
        layout.setPadding(new Insets(20));
        layout.getChildren().addAll(
                titleLabel, sloganLabel, collegeLabel, collegeInput, personalLabel,
                householdSizeInput, incomeInput,
                internationalCheckbox, veteranCheckbox, transferCheckbox,
                calculateButton, tuitionLabel, scholarshipsBox,
                totalAidLabel, remainingTuitionLabel, amountOverLabel
        );

        Scene scene = new Scene(layout, 520, 700);
        primaryStage.setScene(scene);
        primaryStage.show();
    }

    private void appendScholarship(VBox box, Scholarship s, Set<Scholarship> displayedScholarships) {
        if (!displayedScholarships.contains(s)) {
            Label scholarshipLabel = new Label(s.getName() + " - Deadline: " + s.getDeadline() + " - Amount: $" + s.getAmount());
            Hyperlink link = new Hyperlink("More Info");
            link.setOnAction(e -> getHostServices().showDocument(s.getLink()));

            VBox scholarshipInfo = new VBox(5);
            scholarshipInfo.getChildren().addAll(scholarshipLabel, link);
            box.getChildren().add(scholarshipInfo);
            displayedScholarships.add(s);
        }
    }

    private int parseIntSafe(String text, int defaultValue) {
        try {
            return Integer.parseInt(text);
        } catch (NumberFormatException e) {
            return defaultValue;
        }
    }

    public static class Scholarship {
        private final String name;
        private final int amount;
        private final int minGPA;
        private final int maxIncome;
        private final boolean isInternational;
        private final boolean isVeteran;
        private final boolean isTransferScholarship;
        private final String deadline;
        private final String link;

        public Scholarship(String name, int amount, int minGPA, int maxIncome, boolean isInternational, boolean isVeteran, boolean isTransferScholarship, String deadline, String link) {
            this.name = name;
            this.amount = amount;
            this.minGPA = minGPA;
            this.maxIncome = maxIncome;
            this.isInternational = isInternational;
            this.isVeteran = isVeteran;
            this.isTransferScholarship = isTransferScholarship;
            this.deadline = deadline;
            this.link = link;
        }

        public String getName() {
            return name;
        }

        public int getAmount() {
            return amount;
        }

        public String getDeadline() {
            return deadline;
        }

        public String getLink() {
            return link;
        }

        public boolean matchesCriteria(int householdSize, int income, boolean userIsInternational, boolean userIsVeteran, boolean userIsTransfer) {
            if (isInternational && !userIsInternational) return false;
            if (isVeteran && !userIsVeteran) return false;
            if (isTransferScholarship && !userIsTransfer) return false;
            if (maxIncome > 0 && income > maxIncome) return false;
            return true;
        }
    }
}
