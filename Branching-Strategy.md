# 💡 Introduction

In a DevOps project, selecting the right branching strategy is crucial for maintaining efficient collaboration, minimizing conflicts, and ensuring smooth code integration and deployment. A branching strategy defines how developers work on features, fix bugs, and handle releases while keeping the codebase organized and stable. It helps teams align their workflows with project goals, enabling continuous integration and delivery.

# 🎯 Selected Strategy

For this project, we selected GitLab Flow as the branching strategy because it strikes the perfect balance between simplicity and structure, making it easier for this young team to adopt and use effectively. Unlike GitHub Flow or trunk-based development (TBD), which require a higher level of organization and may introduce challenges in managing features and releases, GitLab Flow offers greater flexibility while maintaining a clear workflow.

This flexibility is particularly important given the project's currently undefined scope, as it allows us to adapt to changes as requirements emerge. Additionally, with a limited project timeline of just over three months, GitLab Flow ensures a practical and streamlined process that minimizes confusion and maximizes productivity. Unlike more structured approaches, such as GitFlow, GitLab Flow won’t hinder progress with unnecessary complexity, while still helping us avoid potential pitfalls associated with less organized strategies.

# 🔀 About Merging Branches

To apply changes from short-lived feature branches to the main branch, it is necessary to integrate the differing commits into main. Git provides two primary solutions for this: the commands git merge and git rebase.

The git merge command works by taking the changes from one branch and applying them to another, without altering the history of either branch. When you run git merge, Git automatically determines the common base commit between the two branches and applies the changes as a new commit, known as a "merge commit." This process ensures that all changes are integrated into the target branch while maintaining a clear and complete history, showing how branches were combined and at what point. It is particularly useful in workflows where maintaining a record of all development activity is critical for collaboration and debugging. This is called a non-destructive process.

When deciding between merge and rebase in a project, merge is often the safer and more practical choice, especially in collaborative environments. As it preserves the full history of changes, making it easier to trace the codebase's evolution without the risks of rewriting history associated with rebase. In the context of GitLab Flow, where long-lived branches provide natural linearity, rebasing adds little value. Moreover, GitLab Flow best practices explicitly recommend using merge to maintain simplicity and align with the workflow, ensuring a smoother and more reliable process.