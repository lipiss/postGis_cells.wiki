Welcome to the postGis_cells wiki!
Exploring the way to classify cells into core area and buffer area.
    
    DROP TABLE IF EXISTS introducebuffer;
    CREATE TABLE introducebuffer AS
    select
    ST_Buffer(ST_Transform(polygontype,26986),-100)::geometry(Polygon,26986)
    from
    subnetwork_polygon_rncbay1;