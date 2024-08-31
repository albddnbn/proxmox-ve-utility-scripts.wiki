Core functions, <strong><i>contained in the functions directory</i></strong>, are used throughout the main shell scripts in root of repository.

> [!IMPORTANT]
> Print help for any core function: ```./function.sh -h```

# check_pve_item

Checks existence of an item using Proxmox API or command line utilities.

For example, test existence of SDN zone or Virtual Machine ID.

<table>
    <thead>
        <tr>
            <th>Switch</th>
            <th>Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>-h, --help</td>
            <td>help</td>
            <td>Print this help and exit</td>
        </tr>
        <tr>
            <td>-p, --pvesh</td>
            <td>pvesh</td>
            <td><p>pvesh command</p>
<p>ex: pvesh get /cluster/sdn/zones --type simple --output json</p></td>
        </tr>
        <tr>
            <td>-s, --param</td>
            <td>param</td>
            <td>search string, ex: "zone1"</td>
        </tr>
        <tr>
            <td>-c, --param</td>
            <td>param</td>
            <td>column to search in, ex: zone</td>
        </tr>
    </tbody>
</table>  

# create_checklist

Queries Proxmox API using supplied values and allows the user to **select multiple options** from a menu.

<table>
    <thead>
        <tr>
            <th>Switch</th>
            <th>Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>-h, --help</td>
            <td>help</td>
            <td>Print this help and exit</td>
        </tr>
        <tr>
            <td>-b, --backtitle</td>
            <td>backtitle</td>
            <td>Backtitle of the dialog</td>
        </tr>
        <tr>
            <td>-t, --title</td>
            <td>title</td>
            <td>Title of the dialog</td>
        </tr>
        <tr>
            <td>-p, --pvesh</td>
            <td>pvesh</td>
            <td><p>pvesh command</p><p>
ex: pvesh get /cluster/sdn/zones --type simple --output json</p></td>
        </tr>
        <tr>
            <td>-mc, --main_column</td>
            <td>main_column</td>
            <td><p>Main column to grab</p><p>ex: zone</p></td>
        </tr>
        <tr>
            <td>-sc, --second_column</td>
            <td>second_column</td>
            <td><p>Secondary column to grab</p><p>ex: name</p></td>
        </tr>
    </tbody>
</table>

Selected options are 'returned' to a variable.  

# create_text_entry

Creates a **dialog inputbox**, which poses information or a question to the user and allows them to type their reply.

<table>
    <thead>
        <tr>
            <th>Switch</th>
            <th>Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>-h, --help</td>
            <td>help</td>
            <td>Print this help and exit</td>
        </tr>
        <tr>
            <td>-p, --pvesh</td>
            <td>pvesh</td>
            <td><p>pvesh command</p><p>ex: pvesh get /cluster/sdn/zones --type simple --output json</p></td>
        </tr>
        <tr>
            <td>-s, --param</td>
            <td>param</td>
            <td>search string, ex: "zone1"</td>
        </tr>
        <tr>
            <td>-c, --param</td>
            <td>param</td>
            <td>column to search in, ex: zone</td>
        </tr>
    </tbody>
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
    <thead>
        <tr>
            <th>Switch</th>
            <th>Name</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>-h, --help</td>
            <td>help</td>
            <td>Print this help and exit</td>
        </tr>
        <tr>
            <td>-b, --backtitle</td>
            <td>backtitle</td>
            <td>Backtitle of the dialog</td>
        </tr>
        <tr>
            <td>-t, --title</td>
            <td>title</td>
            <td>Title of the dialog</td>
        </tr>
        <tr>
            <td>-p, --pvesh</td>
            <td>pvesh</td>
            <td><p>pvesh command</p><p>ex: pvesh get /cluster/sdn/zones --type simple --output json</p></td>
        </tr>
        <tr>
            <td>-c, --column</td>
            <td>column</td>
            <td><p>column to grab</p><p>ex: zone</p></td>
        </tr>
        <tr>
            <td>-a, --auto</td>
            <td>auto</td>
            <td>auto return option if only one</td>
        </tr>
    </tbody>
</table>