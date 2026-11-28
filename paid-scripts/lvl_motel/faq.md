# FAQ

<details>

<summary>Where do I add a new motel or apartment building?</summary>

In game with `/moteladmin`. Properties are not in the config. The built-in starter set is only created when the database has no properties.

</details>

<details>

<summary>The apartment entrance or storage is in a wrong place</summary>

`/moteladmin`, Interiors, visit the interior, stand on the right spot and press Set here. It is saved to the database.

</details>

<details>

<summary>The storage does not open</summary>

The storage opens only inside your unit with the storage permission. Check that your inventory is detected by lvl\_core (server console on start).

</details>

<details>

<summary>Tables were not created</summary>

Your database user cannot create tables. Import `INSTALL/lvl_motel.sql` manually.

</details>
