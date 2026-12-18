---
title: People
date: 2022-10-24

type: landing

sections:
  - block: people
    content:
      title: Meet the Team
      text: |-
        <style>
          #section-people .alert {
            display: inline-block;
            color: #dbe9f7;
            background-color: rgba(25, 118, 210, 0.18);
            border: 1px solid #1976d2;
            border-left: 4px solid #ffc857;
          }
          #section-people .alert > div:first-child::before { color: #ffc857; }
          #section-people .alert a { color: #ffc857; border-bottom: none; }
          #section-people .alert a:hover { border-bottom: 1px solid #ffc857; }
        </style>

        {{% callout note %}}
        I am hiring one postdoc. Check out the job ads <a href="https://www.cuhk.edu.cn/zh-hans/recruitment/17643" target="_blank" rel="noopener">here <i class="fas fa-external-link-alt" aria-hidden="true"></i><span class="sr-only"> (opens in a new tab)</span></a>.
        {{% /callout %}}
      # Choose which groups/teams of users to display.
      #   Edit `user_groups` in each user's profile to add them to one or more of these groups.
      user_groups:
          - Principal Investigator
          - PhD Students
          - Research Assistants
          - Administration
          - Visitors
          - Alumni
      sort_by: Params.last_name
      sort_ascending: true
    design:
      show_interests: false
      show_role: true
      show_social: true
---