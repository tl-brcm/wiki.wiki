
1. **Install the new CA Directory** by following the documentation.

2. From the new server, **Create a new DSA instance** with the same prefix as the previous one:
   ```sh
   dxnewdsa new_directory 4389 "ou=siteminder,o=demo,c=us"
   ```

3. **Stop the Directory**:
   ```sh
   dxserver stop new_directory
   ```

4. **Copy the old DXI file to your new server**. Run this from your old server:
   ```sh
   scp servers/old_directory.dxi dsa@new_server:/opt/CA/Directory/dxserver/servers/
   ```

5. **In your new server, do a diff between the files**:
   ```sh
   [dsa@new_server servers]$ diff new_directory.dxi old_directory.dxi 
   8c8
   < source "../schema/default.dxg";
   ---
   > source "../schema/smpolicystore.dxg";
   12c12
   < source "../knowledge/new_directory.dxc";
   ---
   > source "../knowledge/old_directory.dxc";
   18c18
   < source "../limits/default.dxc";
   ---
   > source "../limits/smpolicystore.dxc";
   37a38,39
   > set ignore-name-bindings = true;
   >
   ```

6. **Ensure the different files are copied from the old server to the new server** as well.

7. **Overwrite the content of the file**, EXCEPT the knowledge part. In this case, keep `new_directory.dxc`. Configure your `.dxc` file if necessary.

8. **Stop your old directory instance**, run the following commands from the old server to back up the data from your directory, and copy it to your new server:
   ```sh
   dxserver stop old_directory
   dxdumpdb -f bak/pstore_bak.ldif old_directory
   scp bak/pstore_bak.ldif dsa@new_server:/opt/CA/Directory/dxserver/bak/
   dxserver start old_directory
   ```

9. **From your new server, restore the data and restart**:
   ```sh
   dxloaddb new_directory bak/pstore_bak.ldif
   dxserver start new_directory
   ```

10. **Verify the connection** to the newly created DSA instance using tools like JXplorer.