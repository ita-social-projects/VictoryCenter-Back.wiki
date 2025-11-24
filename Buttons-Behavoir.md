# Clean-up Icon 
<img width="32" height="33" alt="image" src="https://github.com/user-attachments/assets/f7ca714e-8091-4904-9442-b744d8b7f0f4" />

1. The system should display the icon in the field when an Admin:

1.1. inputs values in text fields

1.2. focuses on a text field and the field is not empty

2. When an Admin loses a focus on a field and the field is not empty, system shouldn't display the icon Image in the field.

3. When an Admin clicks on the icon, the system should clean up the corresponding field
4. When the field is highlighted with the error message, the system should display the clean-up icon in red 
<img width="381" height="77" alt="image" src="https://github.com/user-attachments/assets/c6b82d27-9b1e-49f2-a722-c0a385c2c457" />

<img width="474" height="73" alt="image" src="https://github.com/user-attachments/assets/d0cf29d4-3b33-4b5b-b6f1-1bf7e0ff9010" />

# X button

1. When an Admin clicks on the "X" button and all fields in the modal window are empty the system should close the modal window 
2. When an Admin clicks on the "X" button and at least one field in the modal window is not empty the system should display a confirmation pop-up "Зміни будуть втрачені. Бажаєте продовжити?" 

2.1 if an Admin clicks on the "ТАК" button the system:
- closes the confirmation pop-up, 
- closes  the modal window, 
- doesn't save inputs

2.2 if an Admin clicks on the "НІ" button the system:
- closes the confirmation pop-up
- keeps opened the modal window  with all previously filled-in fields preserved