Core functions, <strong><i>contained in the functions directory</i></strong>, are used throughout the main shell scripts in root of repository.

# check_pve_item

Checks existence of an item using Proxmox API or command line utilities.

For example, test existence of SDN zone or Virtual Machine ID.

<table>
<tr>
<td>
Input
</td>
<td>
</td>
</tr>
</table>

# create_checklist

Queries Proxmox API using supplied values and allows the user to **select multiple options** from a menu.

<table>
<tr>
<td>
Input
</td>
<td>
</td>
</tr>
</table>

Selected options are 'returned' to a variable.

# create_text_entry

Creates a **dialog inputbox**, which poses information or a question to the user and allows them to type their reply.

<table>
<tr>
<td>
Input
</td>
<td>
</td>
</tr>
</table>

# functions

## run_spinner  

Runs simple loading spinner while supplied command is executing (quietly using i/o redirection).

## present_form

This is a placeholder, the syntax to create an array, read input from a form, and assign values back to the array was very tricky for me so I thought it'd be a good idea to keep this handy for a bit.

# user_selection_single

Queries Proxmox API and returns list that is presented to the user in a **dialog menu**.

The user is allowed to select **a single option**, which is 'returned' to a variable.

<table>
<tr>
<td>
Input
</td>
<td>
</td>
</tr>
</table>