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
          #section-people .alert { display: inline-block; }
        </style>

        {{% callout note %}}
        <span style="color: red;">I am hiring one postdoc. Check out the job ads <a href="https://www.cuhk.edu.cn/zh-hans/recruitment/17643" target="_blank" rel="noopener" style="text-decoration: none;">here <i class="fas fa-external-link-alt" aria-hidden="true"></i><span class="sr-only"> (opens in a new tab)</span></a>.</span>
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