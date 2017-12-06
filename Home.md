
import com.hikvision.ga.cmss.resource.repository.DO.DeviceDO;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.PagingAndSortingRepository;
import org.springframework.data.repository.query.Param;

import javax.transaction.Transactional;
import java.util.List;

/**
 * 设备DAO
 *
 * @Author wenjiahui
 * @Create 2017/9/27 9:43
 * @Modify By:
 **/
@Transactional
public interface DeviceRepository extends PagingAndSortingRepository<DeviceDO, Long> {

    @Modifying
    @Query ( "update DeviceDO d set d.deleted = true where d.id in :ids" )
    void deleteBatch(@Param ( "ids" ) List<Long> ids);

    @Modifying
    @Query ( value = "update DeviceDO d set d.num = :num, d.name = :name, d.userName = :userName, d.password = :password where d.id = :id" )
    void update(@Param ( "num" ) String num, @Param ( "name" ) String name, @Param ( "userName" ) String userName, @Param ( "password" ) String password, @Param ( "id" ) Long id);

    //    检查设备ids是否属于同一个组织id
    @Query ( value = "select count(d) from DeviceDO d where d.deleted = false and d.areaId = :areaId and d.id in :ids" )
    int isBelongOrg(@Param ( "ids" ) List<Long> ids, @Param ( "areaId" ) Long areaId);

    @Query ( value = "select count(d) from DeviceDO d where d.deleted = false and d.id = :id" )
    Long cntById(@Param ( "id" ) Long id);

    @Query ( value = "select count(d) from DeviceDO d where d.deleted = false and d.areaId = :areaId" )
    Long cntByAreaId(@Param ( "areaId" ) Long areaId);

    @Query ( value = "select count(d) from DeviceDO d where d.deleted = false and d.name like %:name% or d.IPAddress like %:name% and d.areaId = :areaId" )
    Long cntByKey(@Param ( "name" ) String name, @Param ( "areaId" ) Long areaId);

    // for pointService
    @Query ( value = "select d.id from DeviceDO d where d.deleted = false and d.areaId = :areaId" )
    List<Long> findByAreaId(@Param ( "areaId" ) Long areaId);

    // for pointService
    @Query ( value = "select d.id from DeviceDO d where d.deleted = false and d.areaId in :areaIds" )
    List<Long> findByAreaIds(@Param ( "areaIds" ) List<Long> areaIds);

    @Query ( value = "select d from DeviceDO d where d.deleted = false and d.areaId = :areaId" )
    List<DeviceDO> pageListByAreaId(@Param ( "areaId" ) Long areaId, Pageable pageable);

    @Query ( value = "select d from DeviceDO d where d.deleted = false and d.name like %:name% or d.IPAddress like %:name% and d.areaId = :areaId" )
    List<DeviceDO> pageListByKeyAndAreaId(@Param ( "name" ) String name, @Param ( "areaId" ) Long areaId, Pageable pageable);

    //判断有无资源
    @Query ( value = "select count(d) from DeviceDO d where d.deleted = false and d.areaId in :areaIds" )
    public Long cntByAreaIds(@Param ( "areaIds" ) List<Long> areaIds);

    // for pointService and api
    @Query ( value = "select d from DeviceDO d where d.deleted = false and d.areaId = :areaId" )
    List<DeviceDO> listByAreaId(@Param ( "areaId" ) Long areaId);

    @Query ( value = "select d from DeviceDO d where d.deleted = false and d.areaId = :areaId" )
    List<DeviceDO> getByAreaId(@Param ( "areaId" ) Long areaId);

    @Query ( value = "select d from DeviceDO d where d.deleted = false and d.id = :id" )
    DeviceDO findById(@Param ( "id" ) Long id);

}


import com.hikvision.ga.cmss.resource.repository.DO.PointDO;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.PagingAndSortingRepository;
import org.springframework.data.repository.query.Param;

import javax.transaction.Transactional;
import java.util.List;

/**
 * 监控点DAO
 *
 * @Author wenjiahui
 * @Create 2017/10/9 9:43
 * @Modify By:
 **/
@Transactional
public interface PointRepository extends PagingAndSortingRepository<PointDO, Long> {

    @Modifying
    @Query ( "update PointDO p set p.areaId = null where p.deleted = false and p.id in :ids" )
    void disconnect(@Param ( "ids" ) List<Long> ids);

    @Modifying
    @Query ( "update PointDO p set p.areaId = :areaId where p.deleted = false and p.id in :ids" )
    void connect(@Param ( "ids" ) List<Long> ids, @Param ( "areaId" ) Long areaId);

    @Modifying
    @Query ( "update PointDO p set p.deleted = true where p.deviceId in :deviceIds" )
    void deleteByDeviceIds(@Param ( "deviceIds" ) List<Long> deviceIds);

    @Modifying
    @Query ( "update PointDO p set p.num = :num,p.name = :name,p.longitude = :longitude,p.latitude = :latitude where p.deleted = false and p.id = :id" )
    void update(@Param ( "num" ) String num, @Param ( "name" ) String name, @Param ( "longitude" ) String longitude, @Param ( "latitude" ) String latitude, @Param ( "id" ) Long id);

    @Query ( value = "select count(p) from PointDO p where p.deleted = false and p.id =:id" )
    int cntById(@Param ( "id" ) Long id);

    @Query ( value = "select count(p) from PointDO p where p.deleted = false and p.deviceId = :deviceId" )
    int cntByDeviceId(@Param ( "deviceId" ) Long deviceId);

    @Query ( value = "select count(p) from PointDO p where p.deleted = false and p.areaId =:areaId" )
    Long cntByAreaId(@Param ( "areaId" ) Long areaId);

    @Query ( value = "select count(p) from PointDO p where p.deleted = false and p.areaId = :areaId and p.name like %:name%" )
    Long cntByAreaIdAndKey(@Param ( "areaId" ) Long areaId, @Param ( "name" ) String name);

    @Query ( value = "select p from PointDO p where p.deleted = false and p.id =:id" )
    PointDO findById(@Param ( "id" ) Long id);

    //根据设备获取可用监控点
    @Query ( value = "select p from PointDO p where p.deleted = false and p.deviceId in :deviceIds and p.areaId is null " )
    List<PointDO> listOFAvailablePoints(@Param ( "deviceIds" ) List<Long> deviceIds);

    //根据设备获取可用监控点
    @Query ( value = "select p from PointDO p where p.deleted = false and p.deviceId in :deviceIds and p.name like %:name%")
    List<PointDO> listByKey(@Param ( "deviceIds" ) List<Long> deviceIds, @Param ( "name" ) String name);

    @Query ( value = "select p from PointDO p where p.deleted = false and p.areaId =:areaId" )
    List<PointDO> pageListByAreaId(@Param ( "areaId" ) Long areaId, Pageable pageable);

    @Query ( value = "select p from PointDO p where p.deleted = false and p.areaId in :ids" )
    List<PointDO> listByAreaId(@Param ( "ids" ) List<Long> ids);

    @Query ( value = "select p from PointDO p where p.deleted = false and p.areaId =:areaId and p.name like %:name%" )
    List<PointDO> pageListByAreaIdAndKey(@Param ( "areaId" ) Long areaId, @Param ( "name" ) String name, Pageable pageable);

    @Query ( value = "select count(p) from PointDO p where p.deleted = false and p.areaId in :ids " )
    public Long cntByAreaIds(@Param ( "ids" ) List<Long> ids);

    @Query ( value = "select p from PointDO p where p.deleted = false and p.deviceId = :deviceId " )
    List<PointDO> findByDeviceId(@Param ( "deviceId" ) Long deviceId);

    @Query ( value = "select p from PointDO p where p.deleted = false and p.deviceId = :deviceId and p.areaId is null" )
    List<PointDO> findByDeviceId2(@Param ( "deviceId" ) Long deviceId);

    @Query ( value = "select p from PointDO p where p.deleted = false and p.deviceId = :deviceId  and p.areaId is not null" )
    List<PointDO> getByDeviceId(@Param ( "deviceId" ) Long deviceId);

}