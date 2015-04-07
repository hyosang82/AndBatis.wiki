# AndBatis.getInstance(context, SQLMAP_RESOURCE_ID)

# SQLMAP_RESOURCE sample
a xml-formatted query file

                
        <?xml version="1.0" encoding="utf-8"?>
            
        <sqlmap file="sample1.db" version="1">
            <!-- Tables to create when .db created -->
            <default-create>
                <!-- Each table defines -->
                <table name="table01">
                    <column name="col01" type="integer" key="primary" auto_increment="true" />
                                <column name="col02" type="text" default="NO" />
                </table>
            </default-create>
            
            <!-- simple select query define -->
            <statement id="select001">
                SELECT * FROM table01
            </statement>
            
            <!-- CDATA block also usable -->
            <statement id="select002">
                <![CDATA[
                    SELECT * FROM table01
                ]]>
            </statement>

                <!-- SELECT with parameter -->
                <statement id="select003">
                        <![CDATA[
                            SELECT * FROM table01
                                WHERE col01 = #param1#
                        ]]>
                </statement>

                <!-- INSERT statement -->
                <statement id="insert001">
                        <![CDATA[
                                INSERT INTO table01(col02)
                                VALUES(#col1data#)
                        ]]>
                </statement>
            
        </sqlmap>