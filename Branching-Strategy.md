# 💡 Introduction

In a DevOps project, selecting the right branching strategy is crucial for maintaining efficient collaboration, minimizing conflicts, and ensuring smooth code integration and deployment. A branching strategy defines how developers work on features, fix bugs, and handle releases while keeping the codebase organized and stable. It helps teams align their workflows with project goals, enabling continuous integration and delivery.

# 🎯 Selected Strategy

For this project, we selected GitLab Flow as the branching strategy because it strikes the perfect balance between simplicity and structure, making it easier for this young team to adopt and use effectively. Unlike GitHub Flow or trunk-based development (TBD), which require a higher level of organization and may introduce challenges in managing features and releases, GitLab Flow offers greater flexibility while maintaining a clear workflow.

This flexibility is particularly important given the project's currently undefined scope, as it allows us to adapt to changes as requirements emerge. Additionally, with a limited project timeline of just over three months, GitLab Flow ensures a practical and streamlined process that minimizes confusion and maximizes productivity. Unlike more structured approaches, such as GitFlow, GitLab Flow won’t hinder progress with unnecessary complexity, while still helping us avoid potential pitfalls associated with less organized strategies.

# 🔀 About Merging with Git

To apply changes from short-lived feature branches to the main branch, it is necessary to integrate the differing commits into main. Git provides two primary solutions for this: the commands `git merge` and `git rebase`. The `git merge` command integrates changes from a feature branch into the main branch by creating a new "merge commit," which links the histories of both branches while preserving the full context of all changes. This is called a non-destructive process.

When deciding between merge and rebase in a project, merge is often the safer and more practical choice, especially in collaborative environments. As it preserves the full history of changes, making it easier to trace the codebase's evolution without the risks of rewriting history associated with rebase. In the context of GitLab Flow, where long-lived branches provide natural linearity, rebasing adds little value. Moreover, GitLab Flow best practices explicitly recommend using merge to maintain simplicity and align with the workflow, ensuring a smoother and more reliable process.