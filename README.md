Plot 1: Overall Agreement (Human vs ChatGPT)
sns.scatterplot(data=data, x="human_total", y="ai_total", hue="subject", s=70, ax=axes[0]) axes[0].plot([0, 60], [0, 60], linestyle="--", color="black", label="Perfect Agreement (y=x)") axes[0].set_title("Human vs. ChatGPT Total Score (out of 60)") axes[0].set_xlabel("Human Score") axes[0].set_ylabel("ChatGPT Score") axes[0].legend(fontsize=8)

Plot 2: Divergence Distribution by Subject
sns.boxplot(data=data, x="subject_code", y="diff_total", ax=axes[1]) axes[1].axhline(0, linestyle="--", color="red") axes[1].set_title("Scoring Bias by Subject (ChatGPT - Human)") axes[1].set_xlabel("Subject") axes[1].set_ylabel("Score Difference (points)")

Plot 3: Divergence by Question Type (12 vs 18 vs 30 pts)
melted = data.melt( id_vars="subject_code", value_vars=["diff_12", "diff_18", "diff_30"], var_name="Section", value_name="Difference" ) melted["Section"] = melted["Section"].map({ "diff_12": "12-pt (Short)", "diff_18": "18-pt (Medium)", "diff_30": "30-pt (Long/Open)" }) sns.boxplot(data=melted, x="Section", y="Difference", ax=axes[2]) axes[2].axhline(0, linestyle="--", color="red") axes[2].set_title("Where AI Diverges: Question-Type Breakdown") axes[2].set_xlabel("Exam Section") axes[2].set_ylabel("ChatGPT - Human (points)")

plt.tight_layout() plt.show()

# ai-vs-human-grading-
