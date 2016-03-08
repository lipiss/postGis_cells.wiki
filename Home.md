### Welcome to the postGis_cells wiki!
### Installation process of postGis (including postgresql etc...)
Exploring the way to classify cells into core area and buffer area.
    
    DROP TABLE IF EXISTS introducebuffer;
    CREATE TABLE introducebuffer AS
    select
    ST_Buffer(ST_Transform(polygontype,26986),-100)::geometry(Polygon,26986)
    from
    subnetwork_polygon_rncbay1;

    ALTER TABLE concave_099_false ADD COLUMN nocells INT;
    UPDATE concave_099_false
    SET nocells=x.countu
    FROM
    (
    SELECT
    subnetwork,
    COUNT(utrancellid) as countu
    FROM
    sector_location_csv
    GROUP BY subnetwork
    ) as x
    where concave_099_false.subnetwork = x.subnetwork;

    select subnetwork,nocells/sqrkm as ratiocellkm,nocells,sqrkm from concave_099_false;