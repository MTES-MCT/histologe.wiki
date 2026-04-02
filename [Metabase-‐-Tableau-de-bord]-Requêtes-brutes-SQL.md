### Tableau de bord - Désordres

#### Dossiers ayant des désordres dans les deux zones BÂTIMENT et LOGEMENT

```sql
select count(*) as total
from signalement s
where s.statut in ('ACTIVE', 'NEED_VALIDATION', 'CLOSED', 'REFUSED')
  and exists (
      select 1
      from desordre_precision_signalement dps
      inner join desordre_precision dp on dp.id = dps.desordre_precision_id
      inner join desordre_critere dc on dc.id = dp.desordre_critere_id
      where dps.signalement_id = s.id
        and dc.zone_categorie = 'LOGEMENT'
  )
  and exists (
      select 1
      from desordre_precision_signalement dps
      inner join desordre_precision dp on dp.id = dps.desordre_precision_id
      inner join desordre_critere dc on dc.id = dp.desordre_critere_id
      where dps.signalement_id = s.id
        and dc.zone_categorie = 'BATIMENT'
  );
```

#### Dossiers ayant uniquement des désordres dans la zone BÂTIMENT
```sql
select count(*) as total
from signalement s
where s.statut in ('ACTIVE', 'NEED_VALIDATION', 'CLOSED', 'REFUSED')
  and exists (
      select 1
      from desordre_precision_signalement dps
      inner join desordre_precision dp on dp.id = dps.desordre_precision_id
      inner join desordre_critere dc on dc.id = dp.desordre_critere_id
      where dps.signalement_id = s.id
        and dc.zone_categorie = 'BATIMENT'
  )
  and not exists (
      select 1
      from desordre_precision_signalement dps
      inner join desordre_precision dp on dp.id = dps.desordre_precision_id
      inner join desordre_critere dc on dc.id = dp.desordre_critere_id
      where dps.signalement_id = s.id
        and dc.zone_categorie = 'LOGEMENT'
  );
```

#### Dossiers ayant uniquement des désordres dans la zone LOGEMENT

```sql
select count(*) as total
from signalement s
where s.statut in ('ACTIVE', 'NEED_VALIDATION', 'CLOSED', 'REFUSED')
  and exists (
      select 1
      from desordre_precision_signalement dps
      inner join desordre_precision dp on dp.id = dps.desordre_precision_id
      inner join desordre_critere dc on dc.id = dp.desordre_critere_id
      where dps.signalement_id = s.id
        and dc.zone_categorie = 'LOGEMENT'
  )
  and not exists (
      select 1
      from desordre_precision_signalement dps
      inner join desordre_precision dp on dp.id = dps.desordre_precision_id
      inner join desordre_critere dc on dc.id = dp.desordre_critere_id
      where dps.signalement_id = s.id
        and dc.zone_categorie = 'BATIMENT'
  );
```

#### La moyenne du nombre de désordres par dossier
```sql
select round(avg(t.nb_desordres), 2) as moyenne_desordres_par_dossier
from (
    select
        dps.signalement_id,
        count(distinct dp.desordre_critere_id) as nb_desordres
    from desordre_precision_signalement dps
    inner join signalement s on s.id = dps.signalement_id
    inner join desordre_precision dp on dp.id = dps.desordre_precision_id
    where s.statut in ('ACTIVE', 'NEED_VALIDATION', 'CLOSED', 'REFUSED')
    group by dps.signalement_id
) t;
```

#### Les désordres les plus renseignés sur la zone Bâtiment

```sql
with dossiers_batiment_par_critere as (
    select
        dps.signalement_id,
        dc.label_categorie,
        dc.label_critere
    from desordre_precision_signalement dps
    inner join signalement s on s.id = dps.signalement_id
    inner join desordre_precision dp on dp.id = dps.desordre_precision_id
    inner join desordre_critere dc on dc.id = dp.desordre_critere_id
    where s.statut in ('ACTIVE', 'NEED_VALIDATION', 'CLOSED', 'REFUSED')
      and dc.zone_categorie = 'BATIMENT'
    group by
        dps.signalement_id,
        dc.label_categorie,
        dc.label_critere
)
select
    dbpc.label_categorie,
    dbpc.label_critere,
    count(*) as nb_dossiers
from dossiers_batiment_par_critere dbpc
group by
    dbpc.label_categorie,
    dbpc.label_critere
order by nb_dossiers desc, dbpc.label_categorie asc, dbpc.label_critere asc;
```

#### Les désordres les plus renseignés sur la zone Logement
```sql
with dossiers_logement_par_critere as (
    select
        dps.signalement_id,
        dc.label_categorie,
        dc.label_critere
    from desordre_precision_signalement dps
    inner join signalement s on s.id = dps.signalement_id
    inner join desordre_precision dp on dp.id = dps.desordre_precision_id
    inner join desordre_critere dc on dc.id = dp.desordre_critere_id
    where s.statut in ('ACTIVE', 'NEED_VALIDATION', 'CLOSED', 'REFUSED')
      and dc.zone_categorie = 'LOGEMENT'
    group by
        dps.signalement_id,
        dc.label_categorie,
        dc.label_critere
)
select
    dlpc.label_categorie,
    dlpc.label_critere,
    count(*) as nb_dossiers
from dossiers_logement_par_critere dlpc
group by
    dlpc.label_categorie,
    dlpc.label_critere
order by nb_dossiers desc, dlpc.label_categorie asc, dlpc.label_critere asc;
```

#### Répartition par famille de désordres pour les signalements ayant un désordre zone Bâtiment

```sql
with dossiers_batiment_par_categorie as (
    select
        dps.signalement_id,
        dc.label_categorie
    from desordre_precision_signalement dps
    inner join signalement s on s.id = dps.signalement_id
    inner join desordre_precision dp on dp.id = dps.desordre_precision_id
    inner join desordre_critere dc on dc.id = dp.desordre_critere_id
    where s.statut in ('ACTIVE', 'NEED_VALIDATION', 'CLOSED', 'REFUSED')
      and dc.zone_categorie = 'BATIMENT'
    group by dps.signalement_id, dc.label_categorie
),
total_dossiers_batiment as (
    select count(*) as total_dossiers
    from (
        select dbpc.signalement_id
        from dossiers_batiment_par_categorie dbpc
        group by dbpc.signalement_id
    ) t
)
select
    dbpc.label_categorie,
    count(*) as nb_dossiers,
    round(count(*) * 100.0 / tdb.total_dossiers) as pourcentage
from dossiers_batiment_par_categorie dbpc
cross join total_dossiers_batiment tdb
group by dbpc.label_categorie, tdb.total_dossiers
order by nb_dossiers desc, dbpc.label_categorie asc;
```

#### Répartition par famille de désordres pour les signalements ayant un désordre zone Logement

```sql
with dossiers_logement_par_categorie as (
    select
        dps.signalement_id,
        dc.label_categorie
    from desordre_precision_signalement dps
    inner join signalement s on s.id = dps.signalement_id
    inner join desordre_precision dp on dp.id = dps.desordre_precision_id
    inner join desordre_critere dc on dc.id = dp.desordre_critere_id
    where s.statut in ('ACTIVE', 'NEED_VALIDATION', 'CLOSED', 'REFUSED')
      and dc.zone_categorie = 'LOGEMENT'
    group by dps.signalement_id, dc.label_categorie
),
total_dossiers_logement as (
    select count(*) as total_dossiers
    from (
        select dlpc.signalement_id
        from dossiers_logement_par_categorie dlpc
        group by dlpc.signalement_id
    ) t
)
select
    dlpc.label_categorie,
    count(*) as nb_dossiers,
    round(count(*) * 100.0 / tdl.total_dossiers) as pourcentage
from dossiers_logement_par_categorie dlpc
cross join total_dossiers_logement tdl
group by dlpc.label_categorie, tdl.total_dossiers
order by nb_dossiers desc, dlpc.label_categorie asc;
``