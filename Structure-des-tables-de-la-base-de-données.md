## Structure

### Table users

| id | name | password | mail | avatar |

### Table notes

| id | title | descritpion | create_at | update_at | creator |

### Table notes_releases

| id | title | description | content | create_at | update_at | note_id| author |

### Table groups

| id | name | description | icon | admin |

### Table users_groups

| user_id | group_id |

### Table groups_notes

| group_id | note_id | can_modify |

### Table users_notes

| user_id | note_id | can_modify |


## Schéma

![schemabdd](https://cloud.githubusercontent.com/assets/17547174/19724000/2badf2dc-9b7e-11e6-9567-3ad772423372.png)