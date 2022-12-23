# Address Table Stage 2
The original address table just displayed the list of addresses as a table.  In stage 2 a Blazor EditForm<> has been used to provide inline Create, Edit and Delete without needing separate pages or a page refresh.

## Final AddressTable
![Address Table Version 2](https://github.com/BNU-550/WebApps21/blob/main/images/Blazor%20Address%20Table%202.png)

## Adding New Address
This is done using a Blazor EditForm<>

```html
<EditForm Model="@address" OnValidSubmit="@AddAddress">

    <h2 class="mb-3">Add New Addresses</h2>

    <DataAnnotationsValidator />
    <ValidationSummary />

    <button type="submit" class="btn btn-success">Add New Address</button>

    <table class="table table-bordered">
        <thead>
            <tr>
                <th style="width:100px;">House No</th>
                <th>House Name</th>
                <th>Road Name</th>
                <th>Town</th>
                <th>Postcode</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td style="width:100px;">
                    <InputNumber @bind-Value="address.HouseNumber" class="form-control" />
                </td>
                <td>
                    <InputText @bind-Value="address.HouseName" class="form-control" />
                </td>
                <td>
                    <InputText @bind-Value="address.RoadName" class="form-control" />
                </td>
                <td>
                    <InputText @bind-Value="address.PostTown" class="form-control" />
                </td>
                <td>
                    <InputText @bind-Value="address.Postcode" class="form-control" />
                </td>
            </tr>
        </tbody>
    </table>
    
</EditForm>

```